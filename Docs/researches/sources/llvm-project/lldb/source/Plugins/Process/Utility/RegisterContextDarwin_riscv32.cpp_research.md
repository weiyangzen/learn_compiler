# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContextDarwin_riscv32.cpp

## Purpose
Implements the generic Darwin RISC-V 32-bit register context. It defines the LLDB register metadata table, register sets, cache/error handling, scalar read/write dispatch, all-register checkpoint serialization, and register-kind translation for RISC-V GPR, FPR, exception, and CSR state.

## Important APIs/data structures
Key data includes the static `g_register_infos` table, register number arrays for `gpr`, `fpr`, `exc`, and `csr`, `g_reg_sets`, and the `RegisterContextDarwin_riscv32` methods. Important APIs are `GetRegisterCount`, `GetRegisterInfoAtIndex`, `GetRegisterSet`, `ReadRegister`, `WriteRegister`, `ReadAllRegisterValues`, `WriteAllRegisterValues`, and `ConvertRegisterKindToRegisterNumber`.

## Control flow
The constructor initializes per-register-set read/write error caches. Reads map the LLDB register number to a native Darwin flavor, lazily call `ReadGPR`, `ReadFPU`, `ReadEXC`, or `ReadCSR`, and then extract the requested field from the cached struct. Writes read the target set first, update the cached field, then call the matching write helper. Bulk read/write copies the cached structs into or out of a contiguous checkpoint buffer.

## Dependencies
Depends on the paired Darwin RISC-V header for struct layout and virtual read/write hooks, LLDB register metadata types, RISC-V DWARF register numbers, `RegisterValue`, `DataBufferHeap`, logging, and the subclass-provided low-level Darwin thread-state calls.

## Integration points
This file supplies the architecture-neutral Darwin RISC-V behavior that a Mach or other Darwin process plugin subclass must complete by overriding `DoRead*` and `DoWrite*`. Unwind, expression evaluation, and generic register queries enter through the `RegisterContext` virtual interface.

## Risks
The CSR bank path is partially non-scalar: scalar `ReadRegister` and `WriteRegister` return false for `csr_bank`. The bulk read path has an early return before copying CSR data, and `WriteAllRegisterValues` compares `success_count == 3` even after attempting four writes. Offsets and enum ranges must stay aligned with the static metadata table.

## Test/build signals
Build signals are successful compilation of the static register table and enum references. Behavioral signals include LLDB register display for RISC-V Darwin threads, generic PC/SP/FP/RA translation, expression checkpoint push/pop, and tests that cover CSR visibility or failure behavior.
