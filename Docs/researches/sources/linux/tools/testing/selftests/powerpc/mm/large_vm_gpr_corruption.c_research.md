# Research: sources/linux/tools/testing/selftests/powerpc/mm/large_vm_gpr_corruption.c

## Purpose
Detects whether faults or segment lookaside buffer activity across a large virtual address range corrupt general-purpose registers.

## Important APIs/Data Structures
Defines constants `BASE_ADDRESS`, `STRIDE`, `SLB_SIZE`, `NR_MAPPINGS`, a `CHECK_REG` macro, and functions `signal_handler()`, `touch_mappings()`, `test()`, and `main()`.

## Control Flow
The test maps many high-address regions, poisons or records GPR values, triggers accesses and signal paths across the mappings, then checks saved register values for unexpected changes.

## Dependencies
Uses signal, mmap, fork/wait, stdio/stdlib, and `utils.h`; relies on low-level register support from the broader selftest library.

## Integration Points
Part of mm generated programs and complements `wild_bctr.c`/`reg.S` style register-integrity checks.

## Risks
High address assumptions, SLB size assumptions, and signal-context handling are PowerPC-specific. Environment limits may cause mapping failures before the intended corruption check.

## Test/Build Signals
Pass means no checked GPR corruption was observed while touching large VM mappings and handling the associated transitions.
