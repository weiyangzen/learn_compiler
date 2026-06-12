# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextDarwin_x86_64.cpp

## Purpose
Implements the common Darwin x86_64 register context. It provides metadata for GPR, FPU, and exception registers, cached thread-state reads and writes, generic/DWARF register-number translation, checkpoint serialization, and hardware single-step support.

## Important APIs/data structures
Important objects are `g_register_infos`, GPR/FPU/EXC register number arrays, `g_reg_sets`, and methods on `RegisterContextDarwin_x86_64`. It manipulates `GPR`, `FPU`, and `EXC` structs, including ST/MM and XMM byte arrays, and exposes `HardwareSingleStep` by toggling the RFLAGS trace bit.

## Control flow
Register access maps an LLDB register number to a Darwin state flavor, lazily fills the cached state through `DoReadGPR`, `DoReadFPU`, or `DoReadEXC`, and returns either scalar values or byte vectors. Writes update the cached struct and push it through `DoWrite*`. Bulk checkpoint reads and writes copy the native structs in fixed order.

## Dependencies
Depends on the paired header for layouts and abstract hooks, LLDB register definitions, `RegisterValue`, endian helpers, `DataBufferHeap`, and the subclass that implements Mach thread-state calls.

## Integration points
This is the base implementation for `RegisterContextMach_x86_64`. LLDB unwind, expression, stepping, and register-display code interact with it through the standard `RegisterContext` virtual API.

## Risks
The FPU/XMM write case copies bytes and then returns false before calling `WriteRegisterSet`, which is a notable behavior risk. Bulk read/write pointer increments use `sizeof(gpr)` after FPU copies, so checkpoint layout changes need careful validation. Register enum ordering is assumed by range checks.

## Test/build signals
Build signals include successful x86_64 Darwin compilation and override consistency. Runtime signals include register read/write tests, single-step tests, all-register checkpoint push/pop, and unwind tests using DWARF/EHFrame register conversion.
