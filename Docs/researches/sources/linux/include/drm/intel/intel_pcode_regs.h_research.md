# Research: sources/linux/include/drm/intel/intel_pcode_regs.h

## Purpose
Defines Intel PCODE mailbox register offsets, command IDs, status codes, and field encoders used for display and power-management coordination with firmware.

## Important APIs/Data Structures
Key definitions include `GEN6_PCODE_MAILBOX`, ready/error fields, RC6 voltage encode/decode helpers, CDCLK control commands, memory-latency and SAGV/QGV/PSF fields, TCCOLD commands, IPS controls, power setup subcommands, and PVC/XEHP frequency config fields.

## Control Flow
Callers write mailbox command/data registers, poll ready/status bits, decode firmware replies, and compose field values for CDCLK, pipe count, voltage, SAGV, PSF, or power setup operations.

## Dependencies
Depends on `_MMIO`, `REG_BIT`, `REG_GENMASK`, and `REG_FIELD_PREP` style helpers from Intel register headers.

## Integration Points
Integrates display clock programming, memory latency policy, power states, and firmware-managed GT/display coordination with the PCODE mailbox protocol.

## Risks
Mailbox commands are generation-specific and may return different status encodings. Incorrect field packing can request unsupported frequencies, voltage levels, or memory states.

## Test/Build Signals
Build signals are macro availability and use in PCODE helpers. Runtime signals include successful mailbox completion, expected status codes, and stable CDCLK/SAGV/TCCOLD transitions.
