# Research: sources/linux/tools/perf/arch/x86/tests/regs_load.S

## Purpose

`regs_load.S` provides the architecture-specific assembly helper `perf_regs_load`. The helper snapshots general-purpose x86 registers into a caller-provided register array for perf tests or utilities that need current register state.

It has separate implementations for x86-64 and 32-bit x86, selected by `HAVE_ARCH_X86_64_SUPPORT`.

## Important APIs and Data Structures

The exported symbol is `perf_regs_load`, declared with `SYM_FUNC_START()` and `SYM_FUNC_END()`. The input is a pointer to an array-like register storage area: `%rdi` on x86-64, and the stack argument at `8(%esp)` on 32-bit after saving `%edi`.

Offset macros define the layout in 8-byte slots: `AX`, `BX`, `CX`, `DX`, `SI`, `DI`, `BP`, `SP`, `IP`, `FLAGS`, segment selectors, and on x86-64 `R8` through `R15`.

## Control Flow

The function stores register values sequentially into the output buffer, synthesizes the caller stack pointer by adding past the return address, stores the return address as `IP`, writes zero for flags and segment-register slots, and returns.

The 32-bit implementation temporarily saves `%edi` because it needs `%edi` as the destination pointer while still reporting the caller's original DI value.

## Dependencies

The assembly depends on `linux/linkage.h` for symbol macros and on the expected perf register index layout matching the hard-coded offset macros. It also depends on System V x86 calling conventions and stack layout at function entry.

## Integration Points

The symbol is linked into perf's x86 test/utility code wherever `perf_regs_load` is declared. Its output is meant to align with perf's register naming/indexing contract so later code can interpret the array as a snapshot of machine registers.

The `.note.GNU-stack` section integrates with the linker to mark the object as not requiring an executable stack.

## Risks

The helper is ABI-sensitive. Changing call conventions, register-slot order, or pointer width assumptions can corrupt the snapshot. `FLAGS` and segment registers are intentionally zeroed rather than captured, so callers must not treat them as real current values.

The x86-64 implementation writes `%rdi` after using `%rdi` as the output pointer, so it records the destination pointer value rather than a separate caller argument value. That is expected for this helper's calling convention but important to understand when interpreting results.

## Test/Build Signals

Assembly build success verifies symbol macros and target-mode instructions are accepted. Runtime validation should check that the returned array contains plausible GPRs, stack pointer excludes the `perf_regs_load` call frame, and instruction pointer matches the caller return address. Linker warnings about executable stack would indicate the GNU-stack note is missing or ineffective.
