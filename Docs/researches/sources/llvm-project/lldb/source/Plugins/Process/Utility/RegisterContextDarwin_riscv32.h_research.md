# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextDarwin_riscv32.h

## Purpose
Declares the abstract Darwin RISC-V 32-bit `RegisterContext` implementation and the native thread-state structures used by its implementation file.

## Important APIs/data structures
The class derives from `lldb_private::RegisterContext`. Public APIs override register enumeration, register sets, single-register read/write, all-register read/write, and kind conversion. Data structures include `GPR`, `FPU`, `EXC`, and `CSR`, plus Darwin flavor constants, word counts, cached state fields, and read/write error arrays.

## Control flow
The header defines the template method split: common code owns caching and LLDB-facing dispatch, while subclasses must implement `DoReadGPR`, `DoReadFPU`, `DoReadEXC`, `DoReadCSR`, and the matching write hooks. Helper functions route register numbers to sets and expose the static register info table.

## Dependencies
Depends on `lldb/Target/RegisterContext.h` and LLDB private declarations. The implementation depends on these exact struct layouts to call Darwin thread-state APIs and to serialize checkpoints.

## Integration points
Used by Darwin/Mach RISC-V process support as a base class. It is also the contract consumed by LLDB core register-context clients through virtual `RegisterContext` methods.

## Risks
The hard-coded flavor numbers and struct layouts are ABI-sensitive. Any mismatch between `GPRWordCount`, `FPUWordCount`, `EXCWordCount`, `CSRWordCount`, and platform kernel expectations can corrupt register transfer. The class is abstract, so link coverage also depends on a concrete subclass.

## Test/build signals
Compile-time signals include all overrides matching `RegisterContext` and no stale enum names. Runtime signals include successful thread-state reads/writes, valid register-set counts, and correct all-register checkpoint sizing.
