# Research: sources/linux/arch/alpha/lib/copy_user.S

## Purpose
Implements generic Alpha `__copy_user`, copying between kernel and user buffers with exception-table recovery and leftover-byte reporting.

## Important APIs/Data Structures
- Exported symbol: `__copy_user`.
- Fault wrappers: `EXI` for input-side faults and `EXO` for output-side faults.
- Internal control labels covering alignment cases and exits: `$37`, `$36`, `$50`, `$57`, `$43`, `$66`, `$65`, `$exitin`, `$exitout`.

## Control Flow
The routine starts with destination alignment handling, copying byte-by-byte until the destination is aligned. It then branches on source alignment to either an aligned quadword loop or an unaligned load/merge/store loop using `ldq_u`, `extql`, and `extqh`. After bulk copy, it finishes with a byte or partial-word tail. Faults on either source or destination land in dedicated fixup exits, and the remaining byte count in `$0` is preserved as the return value.

## Dependencies
- Linux export support and Alpha exception-table format.
- Alpha unaligned-load/store instructions and mask/insert helpers.

## Integration Points
- Core user-copy infrastructure calls `__copy_user` for Alpha-specific copy semantics.
- Works alongside `__clear_user` and the checksum-copy helpers in the same directory.

## Risks
- Separate input/output exception exits make fault handling correct but easy to break.
- Multiple alignment branches increase the chance of off-by-one or stale-byte bugs.
- The function is performance-critical and ABI-critical at once.

## Test/Build Signals
- Build exports `__copy_user` and emits fixup entries.
- Runtime validation includes exact leftover-byte semantics and correct copying across aligned and unaligned user addresses.
