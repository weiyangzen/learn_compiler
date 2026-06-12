# Research: sources/linux/drivers/gpu/drm/xe/xe_pcode_api.h

## Purpose
`xe_pcode_api.h` defines the internal register addresses, bit fields, mailbox commands, subcommands, and status encodings used by the Xe PCODE mailbox implementation and its callers.

## Important APIs/Data Structures
- `PCODE_MAILBOX`, `PCODE_DATA0`, and `PCODE_DATA1` identify the mailbox registers.
- `PCODE_READY`, `PCODE_MB_*`, and `PCODE_ERROR_MASK` define mailbox protocol fields.
- `PCODE_*` error constants map firmware status to driver errors in `xe_pcode.c`.
- Command groups cover min frequency tables, dGPU init status, power setup, power limits, thermal info, late binding, frequency config, fan speed control, scratch registers, and BMG PCIe capability bits.

## Control Flow
This header has no executable control flow. It provides constants used to form mailbox requests and decode register responses.

## Dependencies
It includes `regs/xe_reg_defs.h` for `XE_REG()`, `REG_BIT()`, `REG_GENMASK()`, and related field helpers.

## Integration Points
- `xe_pcode.c` uses the base registers and error constants for all mailbox transactions.
- Power, thermal, fan, late-binding, and frequency code can include this header to build specific PCODE requests.
- Scratch and PCIe capability definitions feed platform diagnostics and status handling.

## Risks
- Constants must match firmware/hardware specs exactly; incorrect bit fields can send valid-looking but wrong commands.
- The file is marked internal to PCODE, so wider inclusion increases coupling to low-level firmware protocol details.
- Adding new mailbox commands without status decoding in `xe_pcode.c` can make failures harder to diagnose.

## Test/Build Signals
- Compile coverage validates macro names and field use.
- Runtime mailbox failures show through PCODE error logs and feature-specific probe/PM failures.
