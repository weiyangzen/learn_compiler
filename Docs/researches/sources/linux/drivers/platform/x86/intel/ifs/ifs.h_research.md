# Research: sources/linux/drivers/platform/x86/intel/ifs/ifs.h

## Purpose
This header defines the Intel In Field Scan firmware format, MSR constants, status bitfields, shared state structures, and cross-file declarations for the IFS driver.

## Important APIs/Data Structures
Key definitions include SAF, Array BIST, and SBAF test type constants; MSR addresses for hash copy, chunk authentication, scan activation/status, array trigger/status, and test control; unions that decode scan, hash, chunk, array, and SBAF status registers; and `struct ifs_data`, `struct ifs_device`, `struct ifs_test_caps`, and `struct ifs_test_msrs`.

## Control Flow
The header does not execute code, but its inline helpers recover `ifs_data`, test capabilities, and MSR descriptors from a sysfs/misc device. Declarations connect `ifs_load_firmware()` from `load.c`, `do_core_test()` from `runtest.c`, and sysfs attribute arrays from `sysfs.c`.

## Dependencies
It depends on Linux device and miscdevice definitions plus x86 MSR semantics used by the unions. The long documentation block describes the sysfs ABI and operational constraints.

## Integration Points
All IFS source files include this header. It is the shared contract between capability registration, firmware authentication, test execution, and sysfs presentation.

## Risks
Bitfield layouts must match Intel hardware MSRs exactly. The same structures cover multiple generations, so generation-specific fields need careful handling. Sysfs ABI text includes operational warnings because tests can isolate cores for up to hundreds of milliseconds.

## Test/Build Signals
Compiler checks catch many struct/member mismatches. Runtime validation comes from correct status decoding in `details`, `status`, `current_batch`, and test execution logs.
