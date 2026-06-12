# Research: sources/llvm-project/lldb/unittests/Process/minidump/RegisterContextMinidumpTest.cpp

## Purpose
This file tests conversion from raw minidump CPU contexts into LLDB register buffers and validates static ARM register metadata.

## Important APIs/Data Structures
The tests use `MinidumpContext_x86_32`, `MinidumpContext_x86_64`, `ConvertMinidumpContext_x86_32`, `ConvertMinidumpContext_x86_64`, `RegisterContextLinux_i386`, `RegisterContextLinux_x86_64`, `RegisterContextMinidump_ARM`, and `RegisterInfo`. Helpers `reg32` and `reg64` read values from converted `DataBuffer` byte offsets.

## Control Flow
The x86 tests fill minidump context structs with known values and flags, reinterpret them as byte arrays, convert through the architecture-specific register interface, and compare every general-purpose and segment register at the expected LLDB register index. The ARM test iterates static register info for both register numbering modes and checks EHFrame, DWARF, and generic register kinds.

## Dependencies
Dependencies include LLDB process utility register contexts, minidump register context headers for x86 and ARM, `DataBuffer`, `StringRef`, and GoogleTest.

## Integration Points
The conversion functions are used by LLDB's minidump process plugin to expose saved crash registers through normal LLDB register interfaces.

## Risks
The tests reinterpret host memory as minidump bytes, so they assume compatible struct layout and endianness for these unit scenarios. Floating-point and vector register conversion is not covered here.

## Test/Build Signals
Passing tests signal that x86/x86_64 GPR conversion preserves register values and ARM register metadata remains usable for unwinding and generic register lookup.
