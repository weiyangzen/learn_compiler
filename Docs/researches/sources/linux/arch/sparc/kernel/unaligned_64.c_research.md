# Research: sources/linux/arch/sparc/kernel/unaligned_64.c

## Purpose
This is the SPARC64 unaligned-access and related instruction-emulation layer. It handles kernel misaligned integer accesses, POPC emulation, LDQ/STQ and no-fault load emulation, and special FP misalignment traps.

## Important APIs/Data Structures
- Core helpers: `compute_effective_address()`, `decode_asi()`, `decode_access_size()`, and `fetch_reg()/fetch_reg_addr()`.
- Main entry point: `kernel_unaligned_trap()`.
- Secondary emulators: `handle_popc()`, `handle_ldf_stq()`, `handle_ld_nf()`, `handle_lddfmna()`, and `handle_stdfmna()`.
- Tracks in-flight kernel unaligned faults via `current_thread_info()->kern_una_regs` and `kern_una_insn`.

## Control Flow
- The kernel trap path decodes instruction class, size, signedness, and ASI, then tries integer emulation through `do_int_load()`/`__do_int_store()`.
- Unsupported kernel FP/atomic forms are fatal.
- Alternate-space little-endian accesses are normalized before or after the raw assembly helper call.
- On helper failure, `kernel_mna_trap_fault()` consults exception tables and may also rewrite `%asi` in `tstate` for AIUS fixups.
- `handle_popc()` emulates illegal POPC instructions by software population count.
- `handle_ldf_stq()` and the `lddfmna/stdfmna` handlers manipulate FPU state directly and route access faults back through the standard access-exception handlers.
- `handle_ld_nf()` implements non-faulting loads by zeroing the destination.

## Dependencies
- Tightly coupled to `traps_64.c`, FPU save/clear helpers, SPARC ASI definitions, exception tables, perf events, and window-flush helpers.
- Uses assembly helpers from `una_asm_64.S`.

## Integration Points
- `traps_64.c` calls into this file from illegal-instruction and unaligned-memory trap handling.
- sun4v/spitfire access-exception functions are reused as fallback when emulated memory operations fault.
- Probe and user-access code indirectly depends on its correctness because exception-table fixups often land here first.

## Risks
- The mixture of instruction emulation, ASI semantics, endianness conversion, and FPU-state surgery makes this file easy to regress.
- `handle_ld_nf()` and FP no-fault variants are semantically special; wrong behavior could silently change user-visible fault handling.
- Many paths branch back into generic exception handlers, so recursion and state-restoration mistakes would be severe.

## Test/Build Signals
- Emits perf software counters for alignment and emulation faults.
- Uses ratelimited logging for kernel unaligned events, which is a strong signal that these paths are expected but exceptional.
- Link/build failures will surface quickly if assembly helper signatures or trap-handler declarations drift.

