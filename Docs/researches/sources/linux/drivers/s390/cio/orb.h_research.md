# Research: sources/linux/drivers/s390/cio/orb.h

## Purpose
`orb.h` defines operation request block layouts for command-mode, transport-mode, and EADM subchannel starts on s390.

## Important APIs and Data Structures
- Defines `struct cmd_orb` for CCW command-mode starts.
- Defines `struct tm_orb` for transport-command-word starts.
- Defines `struct eadm_orb` for EADM asynchronous operation blocks.
- Defines `union orb` containing all three layouts.

## Control Flow
- This is a layout header only; C files fill the appropriate union member before calling `ssch()`.
- Command ORBs carry CCW address/path/options, transport ORBs carry TCW address and priority fields, and EADM ORBs carry AOB address plus priorities/format bits.

## Dependencies
- Depends on Linux integer types and s390 DMA address types.
- Used by `io_sch.h`, `ioasm.c`, `device_fsm.c`, `eadm_sch.c`, and tracepoints.

## Integration Points
- `device_ops.c` and CIO helpers use command/transport ORBs through subchannel private state.
- `eadm_sch.c` fills `orb->eadm` before `ssch()`.
- `trace.h` records `union orb` payloads for `s390_cio_ssch`.

## Risks
- Packed and aligned bitfield layout must match s390 architecture exactly; compiler/layout changes are high risk.
- DMA fields are 32-bit in these ORB formats, so callers must ensure addressability where required.
- Bitfield naming differs by mode; writing the wrong union member would produce invalid hardware requests.

## Test/Build Signals
- Build layout checks are architecture-specific; runtime validation comes from successful `ssch()` for command, transport, and EADM modes.
- Trace output from `s390_cio_ssch` can confirm which ORB mode and addresses were supplied.
