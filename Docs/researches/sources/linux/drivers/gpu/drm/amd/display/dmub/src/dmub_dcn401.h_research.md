# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.h

## Purpose
Defines the DCN401 DMUB register metadata and declares hardware operation callbacks, including the register inbox0/outbox0 interface. It is the public DCN401 contract used by the DMUB service.

## Important APIs/Data Structures
`DMUB_DCN401_REGS()` adds register inbox/outbox registers and `HOST_INTERRUPT_CSR` to the common DMUB register list. `DMUB_DCN401_FIELDS()` adds host interrupt ack/status/enable fields and DMUB register outbox response status. `struct dmub_srv_dcn401_regs` stores const offset/mask/shift tables. Function declarations cover boot, windows, mailboxes, GPINT, diagnostics, inbox0, and register command interfaces.

## Control Flow
No runtime flow in the header. It supplies macro-expanded metadata and signatures consumed by `dmub_dcn401.c` and callback assignment in `dmub_srv.c`.

## Dependencies
Includes `dmub_dcn31.h` for shared DMUB service and command types. The implementation depends on DCN 4.1 generated offset/mask headers.

## Integration Points
`dmub_srv.c` assigns DCN401 callbacks for `DMUB_ASIC_DCN401`, including `send_reg_inbox0_cmd_msg`, response interrupt helpers, and register outbox0 helpers. The register table is referenced through `dmub->regs_dcn401`.

## Risks
The register-message API is broader than older DCN headers and must remain synchronized with firmware command layout and host interrupt semantics. Field-list drift can break interrupt-driven command completion.

## Test/Build Signals
Compile-time checks include generated register names, field names, and exported symbol resolution. Runtime signals are register inbox/outbox command path correctness, interrupt ack/status toggling, and standard DMUB boot/mailbox health.
