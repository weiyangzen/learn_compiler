# Research: sources/linux/arch/mips/kernel/unaligned.c

## Purpose
Handles address-error exceptions caused by unaligned memory accesses and, when policy allows, emulates the offending load/store in software for several MIPS ISA encodings.

## Important APIs/Data Structures
- Major emulators include `emulate_load_store_insn()`, `emulate_load_store_microMIPS()`, and `emulate_load_store_MIPS16e()`.
- `do_ade()` is the address-error exception entry point.
- Debug state includes `unaligned_action` and `unaligned_instructions` under `CONFIG_DEBUG_FS`.
- Uses per-thread flags such as `TIF_FIXADE` and `TIF_LOGADE` to control behavior.

## Control Flow
- `do_ade()` enters exception context, records a perf software event, handles 64-bit bad-address fixups for kernel user-access helpers, rejects instruction-fetch faults, and decides whether to signal immediately based on user/kernel mode and unaligned policy.
- If emulation is allowed, it distinguishes regular MIPS, microMIPS, and MIPS16e instruction streams from EPC mode bits and dispatches to the corresponding emulator.
- Emulator functions decode the faulting instruction, validate access size and user accessibility, perform the load/store through helper macros, compute the correct continuation EPC for branches/delay slots, and update destination registers.
- Faults during emulation roll the register/EPC state back and attempt `fixup_exception()` before signaling `SIGSEGV`, `SIGBUS`, or `SIGILL`.

## Dependencies
- Depends on MIPS instruction-format unions, branch/delay-slot helpers, access helper macros, user access primitives, perf event reporting, and fixup tables from the trap subsystem.
- Policy interacts with `sysmips(MIPS_FIXADE)` implemented in `syscall.c`.

## Integration Points
- Entered from the trap path for address errors.
- Exposes debugfs counters/controls through `mips_debugfs_dir`.
- Influences userspace compatibility for legacy binaries that rely on kernel unaligned emulation.

## Risks
- Instruction decoding covers many ISA variants and partial feature subsets; unsupported instructions intentionally degrade to `SIGBUS`/`SIGILL`.
- Correct branch rollback and continuation is critical when faults occur in delay slots or compressed instruction modes.
- Silent emulation can hide buggy user code, while strict signaling can break compatibility, so policy changes are user-visible.
- Kernel-mode faults rely on exception fixups; missing fixups turn into fatal kernel errors.

## Test/Build Signals
- `arch_initcall(debugfs_unaligned)` creates debugfs controls when enabled.
- Runtime signals include perf alignment-fault accounting and changing behavior via `MIPS_FIXADE`/debugfs.
- No dedicated self-tests are embedded in the file.
