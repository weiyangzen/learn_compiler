# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.h

## Purpose
Defines DCN42 DMUB register metadata and declares the full hardware callback surface for DCN42. It combines DCN35-style runtime register tables and boot/power APIs with DCN401 register inbox/outbox APIs.

## Important APIs/Data Structures
`DMUB_DCN42_REGS()` lists mailbox, code-window, scratch, timer, TMR AXI, DMU clock, register inbox/outbox, and host interrupt registers. `DMUB_DCN42_FIELDS()` includes window enables, VM fields, GPINT interrupt fields, LONO clock gates, and host interrupt fields. `struct dmub_srv_dcn42_regs` stores mutable offset/mask/shift tables. Declarations are grouped for initialization, reset, firmware loading, mailboxes, register inbox/outbox, GPINT, status, boot status/options, diagnostics, and pre-OS info.

## Control Flow
No runtime flow exists in the header. It defines macro expansion and callback signatures consumed by `dmub_dcn42.c` and `dmub_srv.c`.

## Dependencies
Includes `dmub_dcn35.h` and `dmub_dcn401.h`, reflecting reuse of both generations' interfaces. Generated DCN 4.2 offset/mask headers are consumed by the C implementation.

## Integration Points
`dmub_srv.c` uses this header to install all DCN42 callbacks and to maintain global `dmub_srv_dcn42_regs` storage. Service command paths use the declared register inbox/outbox helpers when available.

## Risks
The broad API surface increases risk of signature drift or incomplete implementation. The header assumes the register list and field list cover all operations in `dmub_dcn42.c`; missing host interrupt or DMU clock fields would break newer command and boot behavior.

## Test/Build Signals
Compile-time signals include generated macro compatibility and exported function resolution. Runtime signals include DCN42 register initialization, firmware boot, GPINT, mailboxes, register inbox/outbox interrupts, diagnostics, powered-up checks, and pre-OS info extraction.
