# Research: sources/linux/tools/perf/arch/powerpc/tests/regs_load.S

## Purpose
- Implements `perf_regs_load()` for PowerPC tests by storing live register values into a perf register array.

## Important APIs/Data Structures
- `perf_regs_load` is a global assembly symbol called from PowerPC DWARF unwind tests.
- Offset macros map `PERF_REG_POWERPC_*` positions to 8-byte slots.
- The routine stores GPR0-GPR31 plus NIP, LR, XER, and CTR.

## Control Flow
- The function stores each general-purpose register into the buffer passed in r3.
- It reads LR, XER, and CTR with special-register instructions, stores them, restores r4 from the buffer, and returns with `blr`.

## Dependencies
- Depends on PowerPC assembler syntax and UAPI ptrace/perf register layout staying aligned with the offsets.
- Included in the PowerPC perf test build with the C unwind sample code.

## Integration Points
- Supplies live register snapshots for `tests/dwarf-unwind.c`.
- Matches the `perf_regs_load()` declaration in `include/perf_regs.h`.

## Risks
- Offset drift would silently fill the wrong slots and break unwind tests.
- The NIP value is approximated with LR in this helper, which is suitable for the test pattern but not a general trap-frame capture.

## Test/Build Signals
- Build signal is successful assembly and linkage on PowerPC.
- Runtime signal is DWARF unwind tests receiving non-zero, correctly indexed register data.
