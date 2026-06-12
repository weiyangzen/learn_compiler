# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.h

## Purpose
Defines the DCN35 register/field metadata shape and declares the common DCN35-family DMUB hardware callbacks. It covers DCN35, DCN351, and DCN36 operation surfaces when paired with the right generated register initializer.

## Important APIs/Data Structures
`DMUB_DCN35_REGS()` extends the DCN32-style list with DCN35 scratch coverage and `DMU_CLK_CNTL`. `DMUB_DCN35_FIELDS()` adds LONO clock gate disable fields. `struct dmub_srv_dcn35_regs` stores mutable offset/mask/shift tables. Function declarations cover reset, boot/load, ZFB load, windows, inbox/outbox, GPINT, boot status/options, inbox0, system-memory config, diagnostics, detect/powered-up status, pre-OS info, and register initialization.

## Control Flow
No runtime flow in the header. It defines macro-expanded table layouts and callback signatures used by `dmub_dcn35.c`, `dmub_dcn351.c`, `dmub_dcn36.c`, and `dmub_srv.c`.

## Dependencies
Includes `dmub_dcn31.h`, inheriting shared DMUB register and command types. The implementation relies on generated DCN35/351/36 register headers.

## Integration Points
`dmub_srv.c` stores a static `dmub_srv_dcn35_regs` table and installs these callbacks for several ASICs. Variant initializer files fill the same table shape for their generated register offsets.

## Risks
Because this header is reused across multiple ASIC variants, any register-list change must remain valid for all variants or be split. Clock-gate fields and pre-OS support expose hardware-policy assumptions that must match firmware expectations.

## Test/Build Signals
Build failures surface as missing field macros or incompatible function declarations. Runtime signals include common DCN35-family boot, mailbox, GPINT, diagnostics, detect-required, and pre-OS info behavior.
