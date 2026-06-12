# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/TestAArch64XMLRegistersSVEOnly.py

## Purpose
It validates SVE-only AArch64 target XML subregister behavior, vector granule writes, and register read formatting. In the listed subset, it participates in mock GDB remote protocol coverage for packets, target XML, platform file operations, register layouts, and process control.

## Important APIs/data structures
Important APIs are LLDB Python SB objects and test-suite helpers. Extracted classes/methods include `Responder`, `TestXMLRegisterFlags`, `__init__`, `qXferRead`, `readRegister`, `readRegisters`, `cont`, `writeRegisters`, `check_regs`, `test_v_sub_registers`. Decorators and category markers include `skipIfXmlSupportMissing`, `skipIfRemote`, `skipIfLLVMTargetMissing("AArch64")`. Assertions use `self.assert*`, `self.expect`, `runCmd`, and packet-log helpers where present.

## Control Flow
Test control flows through `self.build()` or mock-server setup, target creation, launch/connect operations, and assertions on stops, packets, variables, or modules. Test methods in this file are `test_v_sub_registers`, with helper methods used to share setup when present.

## Dependencies
Dependencies are restricted to listed fixture files in the same directory plus LLDB test modules imported by name: `textwrap`, `lldb`, `lldbsuite.test.lldbtest`, `lldbsuite.test.decorators`, `lldbsuite.test.gdbclientutils`, `lldbsuite.test.lldbgdbclient`. Mock GDB tests depend on `MockGDBServerResponder`, `GDBRemoteTestBase`, or `GDBPlatformClientTestBase` when imported.

## Integration Points
Integration point is the LLDB API test runner. The test driver builds or synthesizes artifacts, configures LLDB settings/platforms, then validates mock GDB remote protocol coverage for packets, target XML, platform file operations, register layouts, and process control through SB API calls, command expectations, or mock packet logs.

## Risks
Primary risks: decorators show platform- or configuration-sensitive behavior; packet spelling, target XML, and mock responder state must stay synchronized with LLDB protocol parsing.

## test/build signals
Test signal is the LLDB API test runner executing 1 method(s) and all assertions passing. Build signal is `self.build()` or `yaml2obj` completing where used; mock GDB files also require expected packet-log entries and process states.
