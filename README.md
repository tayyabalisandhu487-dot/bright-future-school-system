<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Bright Future School System - Complete School Management</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.5.28/jspdf.plugin.autotable.min.js"></script>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        body { background: #f0f4f8; }
        
        .login-container { min-height: 100vh; display: flex; align-items: center; justify-content: center; background: linear-gradient(135deg, #2c5f2d 0%, #1e3a2f 100%); }
        .login-card { background: white; border-radius: 20px; padding: 40px; width: 100%; max-width: 400px; box-shadow: 0 20px 60px rgba(0,0,0,0.3); }
        .login-logo { text-align: center; margin-bottom: 30px; }
        .login-logo img { max-width: 100px; border-radius: 50%; }
        .login-logo i { font-size: 60px; color: #2c5f2d; background: #e8f0e8; padding: 20px; border-radius: 60px; }
        .input-group { margin-bottom: 20px; }
        .input-group input, .input-group select, .input-group textarea { width: 100%; padding: 12px; border: 2px solid #ddd; border-radius: 10px; font-size: 14px; }
        .btn { background: #2c5f2d; color: white; padding: 10px 20px; border: none; border-radius: 10px; cursor: pointer; font-weight: 600; display: inline-flex; align-items: center; gap: 8px; transition: all 0.3s; font-size: 14px; }
        .btn:hover { transform: translateY(-2px); box-shadow: 0 5px 15px rgba(0,0,0,0.2); }
        .btn-secondary { background: #6c757d; }
        .btn-warning { background: #ffc107; color: #333; }
        .btn-danger { background: #dc3545; }
        .btn-info { background: #17a2b8; }
        .btn-success { background: #28a745; }
        .btn-sm { padding: 5px 10px; font-size: 12px; }
        
        .main-app { display: none; }
        .header { background: white; padding: 15px 20px; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; box-shadow: 0 2px 10px rgba(0,0,0,0.1); gap: 10px; }
        .logo { display: flex; align-items: center; gap: 15px; }
        .logo img { max-height: 50px; border-radius: 10px; }
        .logo i { font-size: 40px; color: #2c5f2d; }
        .nav-tabs { display: flex; gap: 8px; padding: 15px; flex-wrap: wrap; background: white; margin: 15px; border-radius: 15px; }
        .tab-btn { padding: 8px 16px; background: #e8f0e8; border: none; border-radius: 20px; cursor: pointer; font-weight: 600; font-size: 13px; transition: all 0.3s; }
        .tab-btn.active { background: #2c5f2d; color: white; }
        .tab-content { display: none; padding: 15px; }
        .tab-content.active { display: block; }
        .card { background: white; border-radius: 15px; padding: 20px; margin-bottom: 20px; box-shadow: 0 2px 10px rgba(0,0,0,0.05); }
        .dashboard-stats { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px; margin-bottom: 20px; }
        .stat-card { background: linear-gradient(135deg, #2c5f2d, #1e3a2f); color: white; padding: 15px; border-radius: 15px; text-align: center; }
        .stat-card h3 { font-size: 24px; margin: 10px 0; }
        .form-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px; }
        table { width: 100%; border-collapse: collapse; }
        th, td { padding: 10px; text-align: left; border-bottom: 1px solid #eee; }
        th { background: #f8f9fa; }
        .modal { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.5); z-index: 1000; justify-content: center; align-items: center; }
        .modal-content { background: white; padding: 25px; border-radius: 15px; max-width: 600px; width: 90%; max-height: 85vh; overflow-y: auto; }
        
        .notification { position: fixed; top: 20px; right: 20px; padding: 12px 20px; border-radius: 10px; color: white; z-index: 9999; animation: slideIn 0.3s ease; }
        .notification-success { background: #28a745; }
        .notification-error { background: #dc3545; }
        .notification-info { background: #17a2b8; }
        @keyframes slideIn { from { transform: translateX(100%); } to { transform: translateX(0); } }
        
        .status-paid { color: #28a745; font-weight: bold; }
        .status-pending { color: #dc3545; font-weight: bold; }
        .custom-fee-badge { background: #ffc107; color: #333; padding: 2px 6px; border-radius: 10px; font-size: 11px; font-weight: bold; }
        .flex-between { display: flex; justify-content: space-between; align-items: center; gap: 10px; flex-wrap: wrap; }
        @media print { .no-print { display: none; } }
    </style>
</head>
<body>
    <!-- Login Page -->
    <div id="loginPage" class="login-container">
        <div class="login-card">
            <div class="login-logo" id="loginLogoContainer">
                <i class="fas fa-tree"></i>
                <h2>Bright Future School System</h2>
                <p>Complete School Management System</p>
            </div>
            <form id="loginForm">
                <div class="input-group"><input type="text" id="username" placeholder="Username" required></div>
                <div class="input-group"><input type="password" id="password" placeholder="Password" required></div>
                <button type="submit" class="btn" style="width:100%">Login</button>
            </form>
        </div>
    </div>

    <!-- Main Application -->
    <div id="mainApp" class="main-app">
        <div class="header">
            <div class="logo" id="schoolLogo">
                <i class="fas fa-tree"></i>
                <h1>Bright Future School System</h1>
            </div>
            <div class="flex-between">
                <button id="changeLogoBtn" class="btn btn-info btn-sm"><i class="fas fa-image"></i> Logo</button>
                <span id="adminName" style="margin: 0 10px;"></span>
                <button id="changePasswordBtnHeader" class="btn btn-secondary btn-sm"><i class="fas fa-key"></i> Change Pwd</button>
                <button id="logoutBtn" class="btn btn-danger btn-sm">Logout</button>
            </div>
        </div>

        <div class="nav-tabs">
            <button class="tab-btn active" data-tab="dashboard">Dashboard</button>
            <button class="tab-btn" data-tab="students">Students</button>
            <button class="tab-btn" data-tab="feeCollection">Fee Collection</button>
            <button class="tab-btn" data-tab="feeReports">Fee Reports</button>
            <button class="tab-btn" data-tab="feeStructure">Fee Structure</button>
            <button class="tab-btn" data-tab="teachers">Teachers</button>
            <button class="tab-btn" data-tab="results">Results</button>
            <button class="tab-btn" data-tab="resultCards">Result Cards</button>
            <button class="tab-btn" data-tab="settings">Settings</button>
            <button class="tab-btn" data-tab="admins">Admins</button>
        </div>

        <!-- Dashboard Tab -->
        <div id="dashboardTab" class="tab-content active">
            <div class="dashboard-stats">
                <div class="stat-card"><i class="fas fa-users"></i><h3 id="totalStudents">0</h3><p>Total Students</p></div>
                <div class="stat-card"><i class="fas fa-chalkboard-teacher"></i><h3 id="totalTeachers">0</h3><p>Total Teachers</p></div>
                <div class="stat-card"><i class="fas fa-rupee-sign"></i><h3 id="totalCollected">PKR 0</h3><p>Total Collected</p></div>
                <div class="stat-card"><i class="fas fa-clock"></i><h3 id="totalPending">PKR 0</h3><p>Total Pending</p></div>
                <div class="stat-card"><i class="fas fa-chart-line"></i><h3 id="collectionRate">0%</h3><p>Collection Rate</p></div>
            </div>
            <div class="card"><h3>Monthly Fee Collection</h3><canvas id="feeChart" style="max-height: 300px;"></canvas></div>
        </div>

        <!-- Students Tab with Custom Fee Management -->
        <div id="studentsTab" class="tab-content">
            <div id="capacityAlert"></div>
            <div class="card">
                <h3><i class="fas fa-user-plus"></i> Register New Student</h3>
                <form id="studentForm">
                    <input type="hidden" id="editStudentId">
                    <div class="form-grid">
                        <div><label>Full Name *</label><input type="text" id="studentName" required></div>
                        <div><label>Father's Name *</label><input type="text" id="fatherName" required></div>
                        <div><label>Class</label><select id="studentClass">
                            <option>Nursery</option><option>KG</option><option>1st</option><option>2nd</option><option>3rd</option>
                            <option>4th</option><option>5th</option><option>6th</option><option>7th</option><option>8th</option>
                            <option>9th</option><option>10th</option><option>11th</option><option>12th</option>
                        </select></div>
                        <div><label>Section</label><input type="text" id="section" placeholder="A, B, C"></div>
                        <div><label>Roll Number</label><input type="text" id="rollNo"></div>
                        <div><label>Parent Contact *</label><input type="text" id="parentContact" required></div>
                        <div><label>Email</label><input type="email" id="studentEmail"></div>
                        <div><label>Family ID</label><input type="text" id="familyId"></div>
                        <div><label>Custom Monthly Fee (Optional)</label><input type="number" id="customFee" placeholder="Leave blank for class default"></div>
                        <div><label>Student Photo</label><input type="file" id="photoUpload" accept="image/*"></div>
                        <div id="photoPreview"></div>
                        <input type="hidden" id="photoUrl">
                    </div>
                    <button type="submit" class="btn"><i class="fas fa-save"></i> Save Student</button>
                    <button type="button" id="generateFamilyBtn" class="btn btn-secondary">Generate Family ID</button>
                </form>
            </div>

            <!-- Student List Section -->
            <div class="card">
                <div class="flex-between">
                    <h3>Students List</h3>
                    <div style="display: flex; gap: 8px;">
                        <button id="exportExcelBtn" class="btn btn-success btn-sm"><i class="fas fa-file-excel"></i> Excel</button>
                        <button id="exportPDFBtn" class="btn btn-danger btn-sm"><i class="fas fa-file-pdf"></i> PDF</button>
                    </div>
                </div>
                <input type="text" id="searchStudent" placeholder="Search by name or class..." style="width:100%; padding:10px; margin: 10px 0;">
                <div style="overflow-x:auto; max-height: 400px; overflow-y: auto;">
                    <table id="studentsTable" style="width:100%">
                        <thead>
                            <tr>
                                <th>Photo</th><th>Name</th><th>Class</th><th>Monthly Fee</th><th>Paid</th><th>Pending</th><th>Actions</th>
                            </tr>
                        </thead>
                        <tbody id="studentsTableBody"></tbody>
                    </table>
                </div>
            </div>

            <!-- Custom Fee Edit Modal -->
            <div id="customFeeModal" class="modal">
                <div class="modal-content">
                    <h3><i class="fas fa-edit"></i> Edit Student Fee</h3>
                    <div id="feeEditStudentInfo"></div>
                    <hr style="margin: 15px 0;">
                    
                    <div class="form-grid">
                        <div><label>Current Monthly Fee</label><input type="text" id="currentFeeDisplay" readonly style="background:#f0f0f0;"></div>
                        <div><label>New Monthly Fee (PKR)</label><input type="number" id="newCustomFee" placeholder="Enter custom fee amount"></div>
                        <div><label>Fee Type</label><select id="feeEditType">
                            <option value="custom">Custom Fee (Different from class)</option>
                            <option value="default">Use Class Default Fee</option>
                        </select></div>
                        <div><label>Reason for Change</label><input type="text" id="feeChangeReason" placeholder="e.g., Scholarship, Special case"></div>
                    </div>
                    
                    <div style="margin: 15px 0; padding: 10px; background: #e8f0e8; border-radius: 8px;">
                        <h4>Fee History</h4>
                        <div id="feeHistoryList"></div>
                    </div>
                    
                    <div style="margin-top: 15px; display: flex; gap: 10px; justify-content: flex-end;">
                        <button id="saveCustomFeeBtn" class="btn btn-success"><i class="fas fa-save"></i> Update Fee</button>
                        <button id="closeCustomFeeModal" class="btn btn-secondary">Close</button>
                    </div>
                </div>
            </div>
        </div>

        <!-- Fee Collection Tab -->
        <div id="feeCollectionTab" class="tab-content">
            <div class="card">
                <h3><i class="fas fa-money-bill-wave"></i> Record Fee Payment</h3>
                <div class="form-grid">
                    <div><label>Select Student</label><select id="feeStudentSelect"></select></div>
                    <div><label>Month/Year</label><input type="month" id="feeMonth"></div>
                    <div><label>Amount (PKR)</label><input type="number" id="feeAmount" placeholder="Enter amount"></div>
                    <div><label>Payment Method</label><select id="paymentMethod">
                        <option>Cash</option><option>Bank Transfer</option><option>EasyPaisa</option>
                        <option>JazzCash</option><option>Cheque</option>
                    </select></div>
                </div>
                <button id="recordPaymentBtn" class="btn"><i class="fas fa-save"></i> Record Payment</button>
                <div class="small-text" style="margin-top: 10px; color: #666;">
                    <i class="fas fa-info-circle"></i> Monthly fee: <span id="displayMonthlyFee">-</span>
                </div>
            </div>
            
            <div class="card"><h3><i class="fas fa-exclamation-triangle"></i> Pending Fee Alerts</h3><div id="pendingAlerts"></div></div>
            <div class="card"><h3><i class="fas fa-history"></i> Recent Transactions</h3><div id="recentTransactions"></div></div>
        </div>

        <!-- Fee Reports Tab -->
        <div id="feeReportsTab" class="tab-content">
            <div class="card">
                <h3><i class="fas fa-file-alt"></i> Generate Reports</h3>
                <div class="form-grid">
                    <div><label>Report Type</label><select id="reportType">
                        <option>Class-wise Collection</option><option>Student-wise Dues</option>
                        <option>Custom Fee Students</option>
                    </select></div>
                    <div><label>Select Class</label><select id="reportClass"><option>All</option></select></div>
                </div>
                <button id="generateReportBtn" class="btn"><i class="fas fa-chart-bar"></i> Generate Report</button>
                <div id="reportOutput" style="margin-top: 20px; overflow-x: auto;"></div>
            </div>
        </div>

        <!-- Fee Structure Tab -->
        <div id="feeStructureTab" class="tab-content">
            <div class="card">
                <h3><i class="fas fa-cog"></i> Configure Default Fee Structure by Class</h3>
                <p class="small-text">This sets the default fee for each class. Individual students can have custom fees.</p>
                <div id="feeStructureGrid" class="form-grid"></div>
                <button id="saveFeeStructureBtn" class="btn" style="margin-top: 15px;"><i class="fas fa-save"></i> Save Default Structure</button>
            </div>
            <div class="card">
                <h3><i class="fas fa-percent"></i> Discount & Concessions</h3>
                <div class="form-grid">
                    <div><label>Select Student</label><select id="discountStudentSelect"></select></div>
                    <div><label>Discount Type</label><select id="discountType"><option>Percentage</option><option>Fixed Amount</option></select></div>
                    <div><label>Discount Value</label><input type="number" id="discountValue" placeholder="Enter value"></div>
                    <div><label>Reason</label><input type="text" id="discountReason" placeholder="e.g., Sibling, Merit"></div>
                </div>
                <button id="applyDiscountBtn" class="btn">Apply Discount</button>
                <div id="activeDiscounts" style="margin-top: 15px;"></div>
            </div>
        </div>

        <!-- Teachers Tab -->
        <div id="teachersTab" class="tab-content">
            <div class="card">
                <div class="flex-between">
                    <h3><i class="fas fa-user-tie"></i> Teacher Management</h3>
                    <button id="showAddTeacherForm" class="btn btn-sm"><i class="fas fa-plus"></i> Add Teacher</button>
                </div>
                <div id="addTeacherForm" style="display:none;" class="card">
                    <h4>Register Teacher</h4>
                    <form id="teacherForm">
                        <div class="form-grid">
                            <div><label>Name *</label><input type="text" id="teacherName" required></div>
                            <div><label>Qualification</label><input type="text" id="qualification"></div>
                            <div><label>Subjects</label><input type="text" id="subjects"></div>
                            <div><label>Assigned Class</label><select id="teacherClass"></select></div>
                            <div><label>Phone *</label><input type="text" id="teacherPhone" required></div>
                            <div><label>Email</label><input type="email" id="teacherEmail"></div>
                        </div>
                        <button type="submit" class="btn">Save Teacher</button>
                        <button type="button" id="cancelTeacherForm" class="btn btn-secondary">Cancel</button>
                    </form>
                </div>
                <div id="teachersList"></div>
            </div>
        </div>

        <!-- Results Tab -->
        <div id="resultsTab" class="tab-content">
            <div class="card">
                <h3><i class="fas fa-edit"></i> Result Management</h3>
                <div class="form-grid">
                    <div><label>Select Student</label><select id="resultStudentSelect"></select></div>
                    <div><label>Exam Type</label><select id="examType">
                        <option>Monthly Test</option><option>Quarterly Exam</option>
                        <option>Half-Yearly</option><option>Annual Exam</option>
                    </select></div>
                </div>
                <div id="resultsEntryForm" style="display:none;" class="card">
                    <h4>Enter Result</h4>
                    <div class="form-grid">
                        <div><label>Subject</label><input type="text" id="subject" placeholder="e.g., Mathematics"></div>
                        <div><label>Marks Obtained</label><input type="number" id="marksObtained"></div>
                        <div><label>Total Marks</label><input type="number" id="totalMarks" value="100"></div>
                    </div>
                    <button id="saveResultBtn" class="btn">Save Result</button>
                    <button id="cancelResultBtn" class="btn btn-secondary">Cancel</button>
                </div>
                <button id="addResultBtn" class="btn"><i class="fas fa-plus"></i> Add New Result</button>
                <div id="resultsList" style="margin-top: 15px;"></div>
            </div>
        </div>

        <!-- Result Cards Tab -->
        <div id="resultCardsTab" class="tab-content">
            <div class="card">
                <h3><i class="fas fa-id-card"></i> Generate Result Cards</h3>
                <div class="form-grid">
                    <div><label>Select Student</label><select id="resultCardStudentSelect"></select></div>
                    <div><label>Select Exam</label><select id="resultCardExamSelect">
                        <option value="all">All Exams</option>
                        <option>Monthly Test</option><option>Quarterly Exam</option>
                        <option>Half-Yearly</option><option>Annual Exam</option>
                    </select></div>
                    <div><label>Academic Year</label><input type="text" id="academicYear" placeholder="2024-2025" value="2024-2025"></div>
                </div>
                <div style="display: flex; gap: 10px; margin-top: 15px;">
                    <button id="generateResultCardBtn" class="btn btn-success"><i class="fas fa-file-alt"></i> Generate Card</button>
                    <button id="printResultCardBtn" class="btn btn-warning"><i class="fas fa-print"></i> Print</button>
                </div>
                <div id="resultCardOutput" style="margin-top: 20px;"></div>
            </div>
        </div>

        <!-- Settings Tab -->
        <div id="settingsTab" class="tab-content">
            <div class="card">
                <h3><i class="fas fa-envelope"></i> Notification Settings</h3>
                <div class="form-grid">
                    <div><label>Email Address</label><input type="email" id="emailAddress" placeholder="school@example.com"></div>
                    <div><label><input type="checkbox" id="enableEmailNotifications"> Enable Email Notifications</label></div>
                    <div><label><input type="checkbox" id="enableSMSAlerts"> Enable SMS Alerts</label></div>
                </div>
                <button id="saveNotificationSettings" class="btn">Save Settings</button>
                <button id="sendBulkRemindersBtn" class="btn btn-warning"><i class="fas fa-bell"></i> Send Reminders</button>
            </div>
            <div class="card">
                <h3><i class="fas fa-image"></i> School Branding</h3>
                <div class="form-grid">
                    <div><label>School Logo</label><input type="file" id="schoolLogoUpload" accept="image/*"></div>
                    <div><label>School Name</label><input type="text" id="schoolName" placeholder="Bright Future School System"></div>
                    <div><label>School Address</label><textarea id="schoolAddress" rows="2"></textarea></div>
                    <div><label>Contact Number</label><input type="text" id="schoolPhone"></div>
                </div>
                <button id="saveBrandingBtn" class="btn">Save Branding</button>
            </div>
        </div>

        <!-- Admins Tab -->
        <div id="adminsTab" class="tab-content">
            <div class="card">
                <div class="flex-between">
                    <h3>Admin Management</h3>
                    <button id="createAdminBtn" class="btn btn-sm">Create Admin</button>
                </div>
                <div id="adminsList"></div>
            </div>
        </div>
    </div>

    <!-- Change Password Modal -->
    <div id="changePwdModal" class="modal">
        <div class="modal-content">
            <h3><i class="fas fa-key"></i> Change Password</h3>
            <div class="input-group"><label>Current Password</label><input type="password" id="currentPwd"></div>
            <div class="input-group"><label>New Password</label><input type="password" id="newPwd"></div>
            <div class="input-group"><label>Confirm Password</label><input type="password" id="confirmPwd"></div>
            <div style="display: flex; gap: 10px; margin-top: 15px;">
                <button id="savePasswordBtn" class="btn">Update</button>
                <button id="closePwdModal" class="btn btn-secondary">Cancel</button>
            </div>
        </div>
    </div>

    <div id="notificationContainer"></div>

    <script>
        // Data Structures
        let students = [];
        let feeRecords = [];
        let feeStructure = {
            "Nursery": 3000, "KG": 3500, "1st": 4000, "2nd": 4000, "3rd": 4500,
            "4th": 4500, "5th": 5000, "6th": 5500, "7th": 5500, "8th": 6000,
            "9th": 7000, "10th": 7500, "11th": 8000, "12th": 8500
        };
        let discounts = [];
        let teachers = [];
        let results = [];
        let admins = [{ username: "admin", password: btoa("owner123"), role: "owner" }];
        let currentUser = null;
        let currentEditStudent = null;
        let notificationSettings = { emailAddress: "", enableEmailNotifications: true, enableSMSAlerts: true };
        let schoolBranding = { logo: "", schoolName: "Bright Future School System", schoolAddress: "", schoolPhone: "" };
        let chart = null;

        function showNotification(message, type = "success") {
            const container = document.getElementById("notificationContainer");
            if (!container) return;
            const notification = document.createElement("div");
            notification.className = `notification notification-${type}`;
            notification.innerHTML = `<i class="fas ${type === 'success' ? 'fa-check-circle' : type === 'error' ? 'fa-exclamation-circle' : 'fa-info-circle'}"></i> ${message}`;
            container.appendChild(notification);
            setTimeout(() => notification.remove(), 3000);
        }

        // Get student's monthly fee (custom if set, otherwise class default)
        function getStudentMonthlyFee(student) {
            if (!student) return 0;
            // If student has custom fee set, use that
            if (student.customFee && student.customFee > 0) {
                return student.customFee;
            }
            // Otherwise use class default
            let baseFee = feeStructure[student.class] || 5000;
            let discount = getStudentDiscount(student.id);
            return baseFee * (1 - discount);
        }

        function getStudentDiscount(studentId) {
            let studentDiscounts = discounts.filter(d => d.studentId === studentId);
            let totalDiscount = 0;
            studentDiscounts.forEach(d => {
                if (d.type === "Percentage") totalDiscount += (d.value / 100);
                else if (d.type === "Fixed Amount") totalDiscount += d.value / (getStudentMonthlyFee(students.find(s => s.id === studentId)) || 5000);
            });
            return Math.min(totalDiscount, 0.5);
        }

        function getStudentTotalPaid(studentId) {
            return feeRecords.filter(f => f.studentId === studentId).reduce((sum, f) => sum + f.amount, 0);
        }

        function getStudentTotalDue(studentId) {
            let student = students.find(s => s.id === studentId);
            if (!student) return 0;
            let monthlyFee = getStudentMonthlyFee(student);
            let totalDue = monthlyFee * 12;
            let paid = getStudentTotalPaid(studentId);
            return Math.max(0, totalDue - paid);
        }

        function updateStudentFee(studentId, newFee, reason) {
            let student = students.find(s => s.id === studentId);
            if (student) {
                let oldFee = getStudentMonthlyFee(student);
                student.customFee = newFee;
                student.feeHistory = student.feeHistory || [];
                student.feeHistory.push({
                    date: new Date().toISOString(),
                    oldFee: oldFee,
                    newFee: newFee,
                    reason: reason,
                    changedBy: currentUser
                });
                saveAll();
                renderAll();
                showNotification(`Fee updated from PKR ${oldFee.toLocaleString()} to PKR ${newFee.toLocaleString()}`, "success");
                return true;
            }
            return false;
        }

        // Save/Load
        function saveAll() {
            localStorage.setItem("bfss_students", JSON.stringify(students));
            localStorage.setItem("bfss_feeRecords", JSON.stringify(feeRecords));
            localStorage.setItem("bfss_feeStructure", JSON.stringify(feeStructure));
            localStorage.setItem("bfss_discounts", JSON.stringify(discounts));
            localStorage.setItem("bfss_teachers", JSON.stringify(teachers));
            localStorage.setItem("bfss_results", JSON.stringify(results));
            localStorage.setItem("bfss_admins", JSON.stringify(admins));
            localStorage.setItem("bfss_notificationSettings", JSON.stringify(notificationSettings));
            localStorage.setItem("bfss_schoolBranding", JSON.stringify(schoolBranding));
        }

        function loadData() {
            students = JSON.parse(localStorage.getItem("bfss_students")) || [];
            feeRecords = JSON.parse(localStorage.getItem("bfss_feeRecords")) || [];
            feeStructure = JSON.parse(localStorage.getItem("bfss_feeStructure")) || feeStructure;
            discounts = JSON.parse(localStorage.getItem("bfss_discounts")) || [];
            teachers = JSON.parse(localStorage.getItem("bfss_teachers")) || [];
            results = JSON.parse(localStorage.getItem("bfss_results")) || [];
            admins = JSON.parse(localStorage.getItem("bfss_admins")) || admins;
            
            // Ensure each student has feeHistory array
            students.forEach(s => {
                if (!s.feeHistory) s.feeHistory = [];
            });
            
            const savedNotifications = localStorage.getItem("bfss_notificationSettings");
            if (savedNotifications) notificationSettings = JSON.parse(savedNotifications);
            
            const savedBranding = localStorage.getItem("bfss_schoolBranding");
            if (savedBranding) schoolBranding = JSON.parse(savedBranding);
            
            applyBranding();
        }

        // Render Functions
        function renderDashboard() {
            let totalCollected = feeRecords.reduce((sum, f) => sum + f.amount, 0);
            let totalPending = students.reduce((sum, s) => sum + getStudentTotalDue(s.id), 0);
            let totalDue = students.reduce((sum, s) => sum + (getStudentMonthlyFee(s) * 12), 0);
            let collectionRate = totalDue > 0 ? (totalCollected / totalDue * 100).toFixed(1) : 0;
            
            document.getElementById("totalStudents").innerHTML = students.length;
            document.getElementById("totalTeachers").innerHTML = teachers.length;
            document.getElementById("totalCollected").innerHTML = `PKR ${totalCollected.toLocaleString()}`;
            document.getElementById("totalPending").innerHTML = `PKR ${totalPending.toLocaleString()}`;
            document.getElementById("collectionRate").innerHTML = `${collectionRate}%`;
            
            let monthlyData = {};
            feeRecords.forEach(f => { if (f.month) monthlyData[f.month] = (monthlyData[f.month] || 0) + f.amount; });
            let ctx = document.getElementById('feeChart')?.getContext('2d');
            if (ctx) {
                if (chart) chart.destroy();
                chart = new Chart(ctx, { 
                    type: 'bar', 
                    data: { 
                        labels: Object.keys(monthlyData).length ? Object.keys(monthlyData) : ['No Data'], 
                        datasets: [{ label: 'Collection (PKR)', data: Object.keys(monthlyData).length ? Object.values(monthlyData) : [0], backgroundColor: '#2c5f2d' }] 
                    },
                    options: { responsive: true, maintainAspectRatio: true }
                });
            }
        }

        function renderStudents() {
            let search = document.getElementById("searchStudent")?.value.toLowerCase() || "";
            let filtered = students.filter(s => s.name?.toLowerCase().includes(search) || s.class?.toLowerCase().includes(search));
            
            const tbody = document.getElementById("studentsTableBody");
            if (!tbody) return;
            
            if (filtered.length === 0) {
                tbody.innerHTML = '发展<td colspan="7" style="text-align:center;">No students found</td> </tr>';
                return;
            }
            
            tbody.innerHTML = filtered.map(s => {
                let monthlyFee = getStudentMonthlyFee(s);
                let isCustom = s.customFee && s.customFee > 0;
                let paid = getStudentTotalPaid(s.id);
                let pending = getStudentTotalDue(s.id);
                let defaultFee = feeStructure[s.class] || 5000;
                
                return `
                    <tr>
                        <td>${s.photoUrl ? `<img src="${s.photoUrl}" style="width:35px;height:35px;border-radius:50%;object-fit:cover;">` : '<i class="fas fa-user-circle" style="font-size:35px;"></i>'}</td>
                        <td><strong>${s.name}</strong><br><small>${s.fatherName}</small></td>
                        <td>${s.class}${s.section ? '-' + s.section : ''}<br><small>Roll: ${s.rollNo || 'N/A'}</small></td>
                        <td>
                            PKR ${monthlyFee.toLocaleString()}/month
                            ${isCustom ? `<br><span class="custom-fee-badge">Custom</span><br><small>(Default: ${defaultFee})</small>` : ''}
                        </td>
                        <td>PKR ${paid.toLocaleString()}</td>
                        <td><span class="${pending > 0 ? 'status-pending' : 'status-paid'}">PKR ${pending.toLocaleString()}</span></td>
                        <td>
                            <button onclick="editStudent('${s.id}')" class="btn btn-sm btn-info"><i class="fas fa-edit"></i></button>
                            <button onclick="openCustomFeeModal('${s.id}')" class="btn btn-sm btn-warning"><i class="fas fa-rupee-sign"></i></button>
                            <button onclick="deleteStudent('${s.id}')" class="btn btn-sm btn-danger"><i class="fas fa-trash"></i></button>
                        </td>
                    </tr>
                `;
            }).join("");
        }

        function openCustomFeeModal(studentId) {
            let student = students.find(s => s.id === studentId);
            if (!student) return;
            currentEditStudent = student;
            
            let currentFee = getStudentMonthlyFee(student);
            let defaultFee = feeStructure[student.class] || 5000;
            
            document.getElementById("feeEditStudentInfo").innerHTML = `
                <div style="background: #e8f0e8; padding: 10px; border-radius: 10px;">
                    <strong>${student.name}</strong> (${student.class})<br>
                    Father: ${student.fatherName}<br>
                    Current Fee: PKR ${currentFee.toLocaleString()}/month<br>
                    Class Default: PKR ${defaultFee.toLocaleString()}/month
                </div>
            `;
            document.getElementById("currentFeeDisplay").value = `PKR ${currentFee.toLocaleString()}`;
            document.getElementById("newCustomFee").value = student.customFee || "";
            document.getElementById("feeChangeReason").value = "";
            
            // Render fee history
            let historyHtml = "";
            if (student.feeHistory && student.feeHistory.length > 0) {
                historyHtml = `
                    <table style="width:100%; font-size:12px;">
                        <thead><tr><th>Date</th><th>Old Fee</th><th>New Fee</th><th>Reason</th><th>By</th></tr></thead>
                        <tbody>
                            ${student.feeHistory.slice().reverse().map(h => `
                                <tr>
                                    <td>${new Date(h.date).toLocaleDateString()}</td>
                                    <td>PKR ${h.oldFee.toLocaleString()}</td>
                                    <td>PKR ${h.newFee.toLocaleString()}</td>
                                    <td>${h.reason || '-'}</td>
                                    <td>${h.changedBy || '-'}</td>
                                </tr>
                            `).join('')}
                        </tbody>
                    </table>
                `;
            } else {
                historyHtml = "<p>No fee change history</p>";
            }
            document.getElementById("feeHistoryList").innerHTML = historyHtml;
            
            document.getElementById("customFeeModal").style.display = "flex";
        }

        function renderSelects() {
            let options = '<option value="">Select Student</option>' + students.map(s => `<option value="${s.id}">${s.name} (${s.class})</option>`).join("");
            
            let selects = ["feeStudentSelect", "discountStudentSelect", "resultStudentSelect", "resultCardStudentSelect"];
            selects.forEach(id => {
                let el = document.getElementById(id);
                if (el) el.innerHTML = options;
            });
            
            // Add event listener for student selection to show monthly fee
            const feeStudentSelect = document.getElementById("feeStudentSelect");
            if (feeStudentSelect) {
                feeStudentSelect.onchange = () => {
                    let studentId = feeStudentSelect.value;
                    if (studentId) {
                        let student = students.find(s => s.id === studentId);
                        if (student) {
                            let monthlyFee = getStudentMonthlyFee(student);
                            document.getElementById("displayMonthlyFee").innerHTML = `PKR ${monthlyFee.toLocaleString()}`;
                            document.getElementById("feeAmount").placeholder = `Enter amount (Suggested: ${monthlyFee})`;
                        }
                    } else {
                        document.getElementById("displayMonthlyFee").innerHTML = "-";
                    }
                };
            }
        }

        function renderFeeStructure() {
            const grid = document.getElementById("feeStructureGrid");
            if (!grid) return;
            grid.innerHTML = Object.entries(feeStructure).map(([className, fee]) => `
                <div>
                    <label>${className}</label>
                    <input type="number" id="fee_${className.replace(/\s/g, '')}" value="${fee}" step="500" class="fee-input">
                    <div class="small-text">Default monthly fee</div>
                </div>
            `).join('');
        }

        function renderPendingAlerts() {
            const container = document.getElementById("pendingAlerts");
            if (!container) return;
            let pendingStudents = students.filter(s => getStudentTotalDue(s.id) > 0).slice(0, 5);
            if (pendingStudents.length === 0) {
                container.innerHTML = "<p>✅ No pending fees!</p>";
                return;
            }
            container.innerHTML = pendingStudents.map(s => {
                let pending = getStudentTotalDue(s.id);
                let monthlyFee = getStudentMonthlyFee(s);
                return `
                    <div style="border-left: 4px solid #dc3545; padding: 10px; margin: 5px 0; background: #fff3f3;">
                        <strong>${s.name}</strong> (${s.class}) - Monthly: PKR ${monthlyFee.toLocaleString()} | Due: PKR ${pending.toLocaleString()}
                        <button onclick="recordPaymentForStudent('${s.id}')" class="btn btn-sm btn-success" style="float:right;">Pay Now</button>
                        <button onclick="openCustomFeeModal('${s.id}')" class="btn btn-sm btn-warning" style="float:right; margin-right: 5px;">Edit Fee</button>
                    </div>
                `;
            }).join("");
        }

        function renderTransactions() {
            const container = document.getElementById("recentTransactions");
            if (!container) return;
            let recent = [...feeRecords].reverse().slice(0, 10);
            if (recent.length === 0) {
                container.innerHTML = "<p>No transactions recorded yet.</p>";
                return;
            }
            container.innerHTML = `<table style="width:100%"><thead><tr><th>Date</th><th>Student</th><th>Month</th><th>Amount</th><th>Method</th></tr></thead><tbody>
                ${recent.map(f => {
                    let student = students.find(s => s.id === f.studentId);
                    return `<tr><td>${new Date(f.date).toLocaleDateString()}</td><td>${student?.name || 'Unknown'}</td><td>${f.month || '-'}</td><td>PKR ${f.amount.toLocaleString()}</td><td>${f.paymentMethod}</td></tr>`;
                }).join('')}
            </tbody></table>`;
        }

        function renderDiscounts() {
            const container = document.getElementById("activeDiscounts");
            if (!container) return;
            if (discounts.length === 0) {
                container.innerHTML = "<p>No active discounts</p>";
                return;
            }
            container.innerHTML = discounts.map(d => {
                let student = students.find(s => s.id === d.studentId);
                return `<div style="padding: 8px; background: #f8f9fa; margin: 5px 0; border-radius: 5px;">
                    <strong>${student?.name || 'Unknown'}</strong> - ${d.type}: ${d.value}${d.type === 'Percentage' ? '%' : ' PKR'} (${d.reason || 'No reason'})
                    <button onclick="removeDiscount('${d.id}')" class="btn btn-sm btn-danger" style="float:right;">Remove</button>
                </div>`;
            }).join("");
        }

        function renderTeachers() {
            const container = document.getElementById("teachersList");
            if (!container) return;
            if (teachers.length === 0) {
                container.innerHTML = "<p>No teachers added yet.</p>";
                return;
            }
            container.innerHTML = '<div class="dashboard-stats">' + teachers.map(t => `
                <div class="teacher-card" style="border:1px solid #ddd; border-radius:10px; padding:15px;">
                    <h4><i class="fas fa-user-tie"></i> ${t.name}</h4>
                    <p><i class="fas fa-graduation-cap"></i> ${t.qualification || 'N/A'}</p>
                    <p><i class="fas fa-book"></i> ${t.subjects || 'N/A'}</p>
                    <p><i class="fas fa-chalkboard"></i> Class: ${t.assignedClass || 'N/A'}</p>
                    <p><i class="fas fa-phone"></i> ${t.phone || 'N/A'}</p>
                    <button onclick="deleteTeacher('${t.id}')" class="btn btn-sm btn-danger">Delete</button>
                </div>
            `).join('') + '</div>';
        }

        function renderResults() {
            const container = document.getElementById("resultsList");
            if (!container) return;
            if (results.length === 0) {
                container.innerHTML = "<p>No results recorded yet.</p>";
                return;
            }
            container.innerHTML = `
                <table style="width:100%"><thead><tr><th>Student</th><th>Exam</th><th>Subject</th><th>Marks</th><th>Percentage</th><th>Grade</th></tr></thead><tbody>
                    ${results.slice().reverse().map(r => {
                        let student = students.find(s => s.id === r.studentId);
                        let percentage = (r.marksObtained / r.totalMarks * 100);
                        let grade = percentage >= 80 ? 'A' : percentage >= 70 ? 'B' : percentage >= 60 ? 'C' : percentage >= 50 ? 'D' : 'F';
                        return `<tr><td>${student?.name || 'Unknown'}</td><td>${r.examType}</td><td>${r.subject}</td><td>${r.marksObtained}/${r.totalMarks}</td><td>${percentage.toFixed(1)}%</td><td>${grade}</td></tr>`;
                    }).join('')}
                </tbody></table>
            `;
        }

        function renderAdmins() {
            const container = document.getElementById("adminsList");
            if (!container) return;
            container.innerHTML = `
                <table style="width:100%"><thead><tr><th>Username</th><th>Role</th><th>Actions</th></tr></thead><tbody>
                    ${admins.map(a => `<tr><td>${a.username}</td><td>${a.role}</td><td>${a.username !== 'admin' ? `<button onclick="deleteAdmin('${a.username}')" class="btn btn-sm btn-danger">Delete</button>` : 'System Admin'}</td></tr>`).join('')}
                </tbody></table>
            `;
        }

        function renderAll() {
            renderDashboard();
            renderStudents();
            renderSelects();
            renderFeeStructure();
            renderPendingAlerts();
            renderTransactions();
            renderDiscounts();
            renderTeachers();
            renderResults();
            renderAdmins();
        }

        function generateResultCard(studentId, examType, academicYear) {
            let student = students.find(s => s.id === studentId);
            if (!student) return "<p style='color:red;'>Student not found</p>";
            
            let studentResults = results.filter(r => r.studentId === studentId);
            if (examType && examType !== 'all') {
                studentResults = studentResults.filter(r => r.examType === examType);
            }
            
            if (studentResults.length === 0) {
                return `<p style='color:red;'>No results available for this student.</p>`;
            }
            
            let subjectMap = new Map();
            studentResults.forEach(r => {
                if (!subjectMap.has(r.subject)) subjectMap.set(r.subject, r);
            });
            
            let subjectResults = Array.from(subjectMap.values());
            let totalMarks = subjectResults.reduce((sum, r) => sum + r.totalMarks, 0);
            let obtainedMarks = subjectResults.reduce((sum, r) => sum + r.marksObtained, 0);
            let overallPercentage = (obtainedMarks / totalMarks * 100);
            let grade = overallPercentage >= 80 ? 'A+' : overallPercentage >= 70 ? 'A' : overallPercentage >= 60 ? 'B' : overallPercentage >= 50 ? 'C' : overallPercentage >= 40 ? 'D' : 'F';
            
            let logoHtml = schoolBranding.logo ? `<img src="${schoolBranding.logo}" style="max-height:60px;">` : '<i class="fas fa-tree" style="font-size: 50px;"></i>';
            
            return `
                <div style="background: white; border-radius: 15px; padding: 20px; margin: 20px 0; border: 2px solid #2c5f2d;">
                    <div style="text-align: center; background: linear-gradient(135deg, #2c5f2d, #1e3a2f); color: white; padding: 20px; margin: -20px -20px 20px -20px; border-radius: 13px 13px 0 0;">
                        ${logoHtml}
                        <h3>${schoolBranding.schoolName}</h3>
                        <p>${schoolBranding.schoolAddress}</p>
                        <h4>ACADEMIC RESULT CARD</h4>
                        <p><strong>Exam:</strong> ${examType === 'all' ? 'Cumulative Results' : examType} | <strong>Year:</strong> ${academicYear}</p>
                    </div>
                    <div style="padding: 15px;">
                        <div style="display: grid; grid-template-columns: repeat(2,1fr); gap: 10px; background: #f8f9fa; padding: 15px; border-radius: 10px; margin-bottom: 20px;">
                            <div><strong>Student:</strong> ${student.name}</div>
                            <div><strong>Father:</strong> ${student.fatherName}</div>
                            <div><strong>Class:</strong> ${student.class}${student.section ? ' - ' + student.section : ''}</div>
                            <div><strong>Roll No:</strong> ${student.rollNo || 'N/A'}</div>
                        </div>
                        <table style="width:100%; border-collapse: collapse; margin: 15px 0;">
                            <thead><tr style="background: #2c5f2d; color: white;"><th style="padding: 8px;">Subject</th><th>Total</th><th>Obtained</th><th>%</th><th>Grade</th></tr></thead>
                            <tbody>
                                ${subjectResults.map(r => {
                                    let p = (r.marksObtained / r.totalMarks * 100);
                                    let g = p >= 80 ? 'A+' : p >= 70 ? 'A' : p >= 60 ? 'B' : p >= 50 ? 'C' : p >= 40 ? 'D' : 'F';
                                    return `<tr><td style="border:1px solid #ddd; padding: 8px;">${r.subject}</td><td style="border:1px solid #ddd; padding: 8px;">${r.totalMarks}</td><td style="border:1px solid #ddd; padding: 8px;">${r.marksObtained}</td><td style="border:1px solid #ddd; padding: 8px;">${p.toFixed(1)}%</td><td style="border:1px solid #ddd; padding: 8px;">${g}</td></tr>`;
                                }).join('')}
                            </tbody>
                        </table>
                        <div style="display: grid; grid-template-columns: repeat(3,1fr); gap: 10px; text-align: center; background: #f8f9fa; padding: 15px; border-radius: 10px;">
                            <div><strong>Total:</strong> ${totalMarks}</div>
                            <div><strong>Obtained:</strong> ${obtainedMarks}</div>
                            <div><strong>Percentage:</strong> ${overallPercentage.toFixed(2)}%</div>
                            <div><strong>Grade:</strong> ${grade}</div>
                        </div>
                    </div>
                </div>
            `;
        }

        function applyBranding() {
            if (schoolBranding.logo) {
                document.querySelectorAll(".logo").forEach(el => {
                    el.innerHTML = `<img src="${schoolBranding.logo}" style="max-height:45px;"> <h1>${schoolBranding.schoolName}</h1>`;
                });
                document.querySelector(".login-logo").innerHTML = `<img src="${schoolBranding.logo}" style="max-width:80px;"><h2>${schoolBranding.schoolName}</h2><p>Complete School Management System</p>`;
            }
            if (schoolBranding.schoolName) {
                document.querySelectorAll(".logo h1, .login-logo h2").forEach(el => {
                    if (el) el.textContent = schoolBranding.schoolName;
                });
            }
            document.getElementById("schoolName").value = schoolBranding.schoolName;
            document.getElementById("schoolAddress").value = schoolBranding.schoolAddress;
            document.getElementById("schoolPhone").value = schoolBranding.schoolPhone;
            document.getElementById("emailAddress").value = notificationSettings.emailAddress;
            document.getElementById("enableEmailNotifications").checked = notificationSettings.enableEmailNotifications;
            document.getElementById("enableSMSAlerts").checked = notificationSettings.enableSMSAlerts;
        }

        // Event Handlers
        function handleStudentSubmit(e) {
            e.preventDefault();
            let id = document.getElementById("editStudentId").value || Date.now().toString();
            let customFee = document.getElementById("customFee").value;
            let student = {
                id: id,
                name: document.getElementById("studentName").value,
                fatherName: document.getElementById("fatherName").value,
                class: document.getElementById("studentClass").value,
                section: document.getElementById("section").value,
                rollNo: document.getElementById("rollNo").value,
                parentContact: document.getElementById("parentContact").value,
                email: document.getElementById("studentEmail").value,
                familyId: document.getElementById("familyId").value || null,
                photoUrl: document.getElementById("photoUrl").value,
                customFee: customFee ? parseFloat(customFee) : null,
                feeHistory: []
            };
            
            if (document.getElementById("editStudentId").value) {
                let index = students.findIndex(s => s.id === id);
                if (index !== -1) {
                    student.feeHistory = students[index].feeHistory || [];
                    students[index] = { ...students[index], ...student };
                }
                showNotification("Student updated!", "success");
            } else {
                if (students.length >= 700) {
                    showNotification("Maximum capacity reached!", "error");
                    return;
                }
                students.push(student);
                showNotification("Student added!", "success");
            }
            
            saveAll();
            document.getElementById("studentForm").reset();
            document.getElementById("editStudentId").value = "";
            document.getElementById("photoPreview").innerHTML = "";
            document.getElementById("photoUrl").value = "";
            document.getElementById("customFee").value = "";
            renderAll();
        }

        function handleRecordPayment() {
            let studentId = document.getElementById("feeStudentSelect").value;
            if (!studentId) { showNotification("Select a student", "error"); return; }
            let amount = parseFloat(document.getElementById("feeAmount").value);
            let month = document.getElementById("feeMonth").value;
            if (!amount || amount <= 0) { showNotification("Enter valid amount", "error"); return; }
            if (!month) { showNotification("Select month/year", "error"); return; }
            
            feeRecords.push({
                id: Date.now().toString(),
                studentId: studentId,
                feeType: "Monthly Tuition",
                amount: amount,
                month: month,
                paymentMethod: document.getElementById("paymentMethod").value,
                receiptNo: "RCPT" + Date.now().toString().slice(-8),
                date: new Date().toISOString()
            });
            saveAll();
            showNotification(`Payment of PKR ${amount.toLocaleString()} recorded for ${month}!`, "success");
            document.getElementById("feeAmount").value = "";
            renderAll();
        }

        function handleGenerateReport() {
            let reportType = document.getElementById("reportType").value;
            let classFilter = document.getElementById("reportClass").value;
            let filteredStudents = classFilter === "All" ? students : students.filter(s => s.class === classFilter);
            
            let html = `<h4>${reportType}</h4><table style="width:100%; border-collapse: collapse; border: 1px solid #ddd;">`;
            
            if (reportType === "Class-wise Collection") {
                let classData = {};
                filteredStudents.forEach(s => {
                    let paid = feeRecords.filter(f => f.studentId === s.id).reduce((sum, f) => sum + f.amount, 0);
                    if (classData[s.class]) classData[s.class] += paid;
                    else classData[s.class] = paid;
                });
                html += `<thead><tr><th>Class</th><th>Total Collected</th><th>Students</th></tr></thead><tbody>`;
                for (let [className, collected] of Object.entries(classData)) {
                    let count = filteredStudents.filter(s => s.class === className).length;
                    html += `<tr><td>${className}</td><td>PKR ${collected.toLocaleString()}</td><td>${count}</td></tr>`;
                }
            } else if (reportType === "Custom Fee Students") {
                let customFeeStudents = filteredStudents.filter(s => s.customFee && s.customFee > 0);
                html += `<thead><tr><th>Student</th><th>Class</th><th>Custom Fee</th><th>Default Fee</th><th>Difference</th><th>Reason</th></tr></thead><tbody>`;
                customFeeStudents.forEach(s => {
                    let defaultFee = feeStructure[s.class] || 5000;
                    let diff = s.customFee - defaultFee;
                    let lastChange = s.feeHistory && s.feeHistory.length > 0 ? s.feeHistory[s.feeHistory.length - 1] : null;
                    html += `<tr>
                        <td>${s.name}</td>
                        <td>${s.class}</td>
                        <td>PKR ${s.customFee.toLocaleString()}</td>
                        <td>PKR ${defaultFee.toLocaleString()}</td>
                        <td class="${diff > 0 ? 'status-pending' : 'status-paid'}">${diff > 0 ? '+' : ''}PKR ${diff.toLocaleString()}</td>
                        <td>${lastChange?.reason || '-'}</td>
                    </tr>`;
                });
                if (customFeeStudents.length === 0) html += `<tr><td colspan="6">No students with custom fees</td></tr>`;
            } else {
                html += `<thead><tr><th>Student</th><th>Class</th><th>Monthly Fee</th><th>Total Paid</th><th>Total Due</th><th>Status</th></tr></thead><tbody>`;
                filteredStudents.forEach(s => {
                    let monthlyFee = getStudentMonthlyFee(s);
                    let paid = getStudentTotalPaid(s.id);
                    let due = getStudentTotalDue(s.id);
                    html += `<tr>
                        <td>${s.name}</td>
                        <td>${s.class}</td>
                        <td>PKR ${monthlyFee.toLocaleString()}</td>
                        <td>PKR ${paid.toLocaleString()}</td>
                        <td>PKR ${due.toLocaleString()}</td>
                        <td class="${due > 0 ? 'status-pending' : 'status-paid'}">${due > 0 ? 'Pending' : 'Paid'}</td>
                    </tr>`;
                });
            }
            
            html += `</tbody></table>`;
            document.getElementById("reportOutput").innerHTML = html;
        }

        function exportToExcel() {
            const headers = ["Name", "Father Name", "Class", "Section", "Contact", "Monthly Fee", "Total Paid", "Total Due"];
            const data = students.map(s => [
                s.name, s.fatherName, s.class, s.section || "", s.parentContact || "",
                getStudentMonthlyFee(s), getStudentTotalPaid(s.id), getStudentTotalDue(s.id)
            ]);
            const wsData = [headers, ...data];
            const ws = XLSX.utils.aoa_to_sheet(wsData);
            const wb = XLSX.utils.book_new();
            XLSX.utils.book_append_sheet(wb, ws, "Students");
            XLSX.writeFile(wb, `Students_${new Date().toISOString().slice(0,10)}.xlsx`);
            showNotification("Exported to Excel!", "success");
        }

        async function exportToPDF() {
            const { jsPDF } = window.jspdf;
            const doc = new jsPDF();
            doc.text("Student List - " + schoolBranding.schoolName, 14, 15);
            doc.text(`Generated: ${new Date().toLocaleDateString()}`, 14, 25);
            const tableData = students.map(s => [s.name, s.fatherName, s.class, s.parentContact || "", getStudentTotalDue(s.id).toString()]);
            doc.autoTable({ head: [["Name", "Father Name", "Class", "Contact", "Total Due"]], body: tableData, startY: 35 });
            doc.save(`Students_${new Date().toISOString().slice(0,10)}.pdf`);
            showNotification("Exported to PDF!", "success");
        }

        // Global Functions
        window.editStudent = (id) => {
            let s = students.find(s => s.id === id);
            if (s) {
                document.getElementById("editStudentId").value = s.id;
                document.getElementById("studentName").value = s.name;
                document.getElementById("fatherName").value = s.fatherName;
                document.getElementById("studentClass").value = s.class;
                document.getElementById("section").value = s.section || "";
                document.getElementById("rollNo").value = s.rollNo || "";
                document.getElementById("parentContact").value = s.parentContact || "";
                document.getElementById("studentEmail").value = s.email || "";
                document.getElementById("familyId").value = s.familyId || "";
                document.getElementById("customFee").value = s.customFee || "";
                if (s.photoUrl) {
                    document.getElementById("photoPreview").innerHTML = `<img src="${s.photoUrl}" style="width:60px;height:60px;border-radius:50%;">`;
                    document.getElementById("photoUrl").value = s.photoUrl;
                }
                showNotification("Edit mode - click Save to update", "info");
                document.querySelector("[data-tab='students']").click();
            }
        };

        window.deleteStudent = (id) => {
            if (confirm("Delete this student? All related records will be deleted.")) {
                students = students.filter(s => s.id !== id);
                feeRecords = feeRecords.filter(f => f.studentId !== id);
                discounts = discounts.filter(d => d.studentId !== id);
                results = results.filter(r => r.studentId !== id);
                saveAll();
                renderAll();
                showNotification("Student deleted!", "success");
            }
        };

        window.deleteTeacher = (id) => {
            if (confirm("Delete this teacher?")) {
                teachers = teachers.filter(t => t.id !== id);
                saveAll();
                renderAll();
                showNotification("Teacher deleted!", "success");
            }
        };

        window.removeDiscount = (id) => {
            discounts = discounts.filter(d => d.id !== id);
            saveAll();
            renderAll();
            showNotification("Discount removed!", "success");
        };

        window.recordPaymentForStudent = (studentId) => {
            document.getElementById("feeStudentSelect").value = studentId;
            let student = students.find(s => s.id === studentId);
            if (student) {
                document.getElementById("displayMonthlyFee").innerHTML = `PKR ${getStudentMonthlyFee(student).toLocaleString()}`;
                document.getElementById("feeAmount").placeholder = `Enter amount (Suggested: ${getStudentMonthlyFee(student)})`;
            }
            document.querySelector("[data-tab='feeCollection']").click();
            document.getElementById("feeAmount").focus();
        };

        window.openCustomFeeModal = openCustomFeeModal;
        window.deleteAdmin = (username) => {
            if (confirm(`Delete admin ${username}?`)) {
                admins = admins.filter(a => a.username !== username);
                saveAll();
                renderAdmins();
                showNotification("Admin deleted!", "success");
            }
        };

        function initEventListeners() {
            document.getElementById("studentForm")?.addEventListener("submit", handleStudentSubmit);
            document.getElementById("recordPaymentBtn")?.addEventListener("click", handleRecordPayment);
            document.getElementById("generateReportBtn")?.addEventListener("click", handleGenerateReport);
            document.getElementById("exportExcelBtn")?.addEventListener("click", exportToExcel);
            document.getElementById("exportPDFBtn")?.addEventListener("click", exportToPDF);
            document.getElementById("sendBulkRemindersBtn")?.addEventListener("click", () => {
                let count = students.filter(s => getStudentTotalDue(s.id) > 0).length;
                showNotification(`Sent reminders to ${count} students`, "success");
            });
            
            document.getElementById("saveFeeStructureBtn")?.addEventListener("click", () => {
                Object.keys(feeStructure).forEach(className => {
                    let input = document.getElementById(`fee_${className.replace(/\s/g, '')}`);
                    if (input) feeStructure[className] = parseFloat(input.value) || 5000;
                });
                saveAll();
                renderAll();
                showNotification("Default fee structure saved!", "success");
            });
            
            document.getElementById("applyDiscountBtn")?.addEventListener("click", () => {
                let studentId = document.getElementById("discountStudentSelect").value;
                if (!studentId) { showNotification("Select a student", "error"); return; }
                let discountValue = parseFloat(document.getElementById("discountValue").value);
                if (!discountValue || discountValue <= 0) { showNotification("Enter valid discount", "error"); return; }
                discounts.push({
                    id: Date.now().toString(),
                    studentId: studentId,
                    type: document.getElementById("discountType").value,
                    value: discountValue,
                    reason: document.getElementById("discountReason").value,
                    date: new Date().toISOString()
                });
                saveAll();
                renderAll();
                showNotification("Discount applied!", "success");
                document.getElementById("discountValue").value = "";
                document.getElementById("discountReason").value = "";
            });
            
            document.getElementById("generateFamilyBtn")?.addEventListener("click", () => {
                document.getElementById("familyId").value = "FAM" + (Math.floor(Math.random() * 9000) + 1000);
            });
            
            // Custom Fee Modal Events
            document.getElementById("saveCustomFeeBtn")?.addEventListener("click", () => {
                if (!currentEditStudent) return;
                let feeType = document.getElementById("feeEditType").value;
                let newFee = null;
                
                if (feeType === "custom") {
                    newFee = parseFloat(document.getElementById("newCustomFee").value);
                    if (!newFee || newFee <= 0) {
                        showNotification("Enter a valid fee amount", "error");
                        return;
                    }
                }
                
                let reason = document.getElementById("feeChangeReason").value || "Manual update";
                updateStudentFee(currentEditStudent.id, newFee, reason);
                document.getElementById("customFeeModal").style.display = "none";
            });
            
            document.getElementById("closeCustomFeeModal")?.addEventListener("click", () => {
                document.getElementById("customFeeModal").style.display = "none";
                currentEditStudent = null;
            });
            
            document.getElementById("showAddTeacherForm")?.addEventListener("click", () => {
                let form = document.getElementById("addTeacherForm");
                form.style.display = form.style.display === "none" ? "block" : "none";
            });
            
            document.getElementById("cancelTeacherForm")?.addEventListener("click", () => {
                document.getElementById("addTeacherForm").style.display = "none";
                document.getElementById("teacherForm").reset();
            });
            
            document.getElementById("teacherForm")?.addEventListener("submit", (e) => {
                e.preventDefault();
                teachers.push({
                    id: Date.now().toString(),
                    name: document.getElementById("teacherName").value,
                    qualification: document.getElementById("qualification").value,
                    subjects: document.getElementById("subjects").value,
                    assignedClass: document.getElementById("teacherClass").value,
                    phone: document.getElementById("teacherPhone").value,
                    email: document.getElementById("teacherEmail").value
                });
                saveAll();
                renderAll();
                document.getElementById("addTeacherForm").style.display = "none";
                document.getElementById("teacherForm").reset();
                showNotification("Teacher added!", "success");
            });
            
            document.getElementById("addResultBtn")?.addEventListener("click", () => {
                let studentId = document.getElementById("resultStudentSelect").value;
                if (!studentId) { showNotification("Select a student first", "error"); return; }
                document.getElementById("resultsEntryForm").style.display = "block";
            });
            
            document.getElementById("cancelResultBtn")?.addEventListener("click", () => {
                document.getElementById("resultsEntryForm").style.display = "none";
                document.getElementById("subject").value = "";
                document.getElementById("marksObtained").value = "";
            });
            
            document.getElementById("saveResultBtn")?.addEventListener("click", () => {
                let studentId = document.getElementById("resultStudentSelect").value;
                if (!studentId) { showNotification("Select a student", "error"); return; }
                let marks = parseFloat(document.getElementById("marksObtained").value);
                let total = parseFloat(document.getElementById("totalMarks").value);
                let subject = document.getElementById("subject").value;
                if (!subject) { showNotification("Enter subject name", "error"); return; }
                if (!marks || marks < 0 || marks > total) { showNotification("Enter valid marks", "error"); return; }
                
                results.push({
                    id: Date.now().toString(),
                    studentId: studentId,
                    examType: document.getElementById("examType").value,
                    subject: subject,
                    marksObtained: marks,
                    totalMarks: total,
                    date: new Date().toISOString()
                });
                saveAll();
                renderAll();
                document.getElementById("resultsEntryForm").style.display = "none";
                document.getElementById("subject").value = "";
                document.getElementById("marksObtained").value = "";
                showNotification("Result saved!", "success");
            });
            
            document.getElementById("generateResultCardBtn")?.addEventListener("click", () => {
                let studentId = document.getElementById("resultCardStudentSelect").value;
                let examType = document.getElementById("resultCardExamSelect").value;
                let academicYear = document.getElementById("academicYear").value;
                if (!studentId) { showNotification("Select a student", "error"); return; }
                let resultCard = generateResultCard(studentId, examType, academicYear);
                document.getElementById("resultCardOutput").innerHTML = resultCard;
            });
            
            document.getElementById("printResultCardBtn")?.addEventListener("click", () => {
                let content = document.getElementById("resultCardOutput").innerHTML;
                if (!content || content.includes("No results")) { showNotification("Generate a result card first", "error"); return; }
                let printWindow = window.open('', '_blank');
                printWindow.document.write(`
                    <html><head><title>Result Card</title>
                    <style>body{font-family:Arial;margin:0;padding:20px;}</style>
                    </head><body>${content}<script>window.print();<\/script></body></html>
                `);
                printWindow.document.close();
            });
            
            document.getElementById("saveNotificationSettings")?.addEventListener("click", () => {
                notificationSettings = {
                    emailAddress: document.getElementById("emailAddress").value,
                    enableEmailNotifications: document.getElementById("enableEmailNotifications").checked,
                    enableSMSAlerts: document.getElementById("enableSMSAlerts").checked
                };
                saveAll();
                showNotification("Settings saved!", "success");
            });
            
            document.getElementById("saveBrandingBtn")?.addEventListener("click", () => {
                const logoFile = document.getElementById("schoolLogoUpload").files[0];
                if (logoFile) {
                    const reader = new FileReader();
                    reader.onload = function(e) {
                        schoolBranding.logo = e.target.result;
                        schoolBranding.schoolName = document.getElementById("schoolName").value;
                        schoolBranding.schoolAddress = document.getElementById("schoolAddress").value;
                        schoolBranding.schoolPhone = document.getElementById("schoolPhone").value;
                        saveAll();
                        applyBranding();
                        showNotification("Branding saved!", "success");
                    };
                    reader.readAsDataURL(logoFile);
                } else {
                    schoolBranding.schoolName = document.getElementById("schoolName").value;
                    schoolBranding.schoolAddress = document.getElementById("schoolAddress").value;
                    schoolBranding.schoolPhone = document.getElementById("schoolPhone").value;
                    saveAll();
                    applyBranding();
                    showNotification("Branding saved!", "success");
                }
            });
            
            document.getElementById("photoUpload")?.addEventListener("change", function(e) {
                let file = e.target.files[0];
                if (file) {
                    let reader = new FileReader();
                    reader.onload = function(event) {
                        document.getElementById("photoPreview").innerHTML = `<img src="${event.target.result}" style="width:60px;height:60px;border-radius:50%;object-fit:cover;">`;
                        document.getElementById("photoUrl").value = event.target.result;
                    };
                    reader.readAsDataURL(file);
                }
            });
            
            document.getElementById("searchStudent")?.addEventListener("input", () => renderStudents());
            
            document.getElementById("changeLogoBtn")?.addEventListener("click", () => {
                document.querySelector("[data-tab='settings']").click();
                document.getElementById("schoolLogoUpload").click();
            });
            
            document.getElementById("createAdminBtn")?.addEventListener("click", () => {
                let username = prompt("Enter username");
                let password = prompt("Enter password");
                if (username && password) {
                    admins.push({ username: username, password: btoa(password), role: "admin" });
                    saveAll();
                    renderAdmins();
                    showNotification("Admin created!", "success");
                }
            });
            
            // Tab switching
            document.querySelectorAll(".tab-btn").forEach(btn => {
                btn.onclick = () => {
                    document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
                    btn.classList.add("active");
                    document.querySelectorAll(".tab-content").forEach(tab => tab.classList.remove("active"));
                    let tabId = btn.dataset.tab + "Tab";
                    document.getElementById(tabId).classList.add("active");
                };
            });
            
            // Password change
            document.getElementById("changePasswordBtnHeader")?.addEventListener("click", () => {
                document.getElementById("changePwdModal").style.display = "flex";
            });
            
            document.getElementById("savePasswordBtn")?.addEventListener("click", () => {
                let user = admins.find(a => a.username === currentUser);
                if (user && user.password === btoa(document.getElementById("currentPwd").value)) {
                    if (document.getElementById("newPwd").value === document.getElementById("confirmPwd").value) {
                        user.password = btoa(document.getElementById("newPwd").value);
                        saveAll();
                        showNotification("Password changed!", "success");
                        document.getElementById("changePwdModal").style.display = "none";
                        document.getElementById("currentPwd").value = "";
                        document.getElementById("newPwd").value = "";
                        document.getElementById("confirmPwd").value = "";
                    } else {
                        showNotification("New passwords don't match", "error");
                    }
                } else {
                    showNotification("Current password incorrect", "error");
                }
            });
            
            document.getElementById("closePwdModal")?.addEventListener("click", () => {
                document.getElementById("changePwdModal").style.display = "none";
            });
        }

        // Auth
        function login(username, password) {
            let user = admins.find(a => a.username === username && a.password === btoa(password));
            if (user) {
                currentUser = username;
                sessionStorage.setItem("bfss_session", JSON.stringify({ user: username, expiry: Date.now() + 86400000 }));
                document.getElementById("loginPage").style.display = "none";
                document.getElementById("mainApp").style.display = "block";
                document.getElementById("adminName").innerHTML = `Welcome, ${username}`;
                loadData();
                renderAll();
                initEventListeners();
                return true;
            }
            showNotification("Invalid credentials", "error");
            return false;
        }

        function checkSession() {
            let session = sessionStorage.getItem("bfss_session");
            if (session) {
                let data = JSON.parse(session);
                if (Date.now() < data.expiry) {
                    currentUser = data.user;
                    document.getElementById("loginPage").style.display = "none";
                    document.getElementById("mainApp").style.display = "block";
                    document.getElementById("adminName").innerHTML = `Welcome, ${currentUser}`;
                    loadData();
                    renderAll();
                    initEventListeners();
                    return true;
                }
            }
            return false;
        }

        document.getElementById("loginForm")?.addEventListener("submit", (e) => {
            e.preventDefault();
            login(document.getElementById("username").value, document.getElementById("password").value);
        });
        
        document.getElementById("logoutBtn")?.addEventListener("click", () => {
            sessionStorage.clear();
            location.reload();
        });

        // Populate class dropdowns
        const classList = ["All", "Nursery", "KG", "1st", "2nd", "3rd", "4th", "5th", "6th", "7th", "8th", "9th", "10th", "11th", "12th"];
        classList.forEach(c => {
            document.querySelectorAll("#reportClass, #teacherClass").forEach(sel => {
                if (sel) {
                    let option = document.createElement("option");
                    option.value = c;
                    option.textContent = c;
                    sel.appendChild(option);
                }
            });
        });

        if (!checkSession()) {
            document.getElementById("loginPage").style.display = "flex";
            document.getElementById("mainApp").style.display = "none";
        }
    </script>
</body>
</html>
