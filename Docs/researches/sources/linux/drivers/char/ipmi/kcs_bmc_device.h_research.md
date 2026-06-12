# Research: sources/linux/drivers/char/ipmi/kcs_bmc_device.h

## Purpose
Defines the provider-side hardware interface for KCS BMC controllers: interrupt-mask control, byte I/O primitives, and device lifecycle hooks used by the common KCS broker.

## Important APIs/data structures
- `struct kcs_bmc_device_ops`: hardware operations for `irq_mask_update`, `io_inputb`, `io_outputb`, and `io_updateb`.
- Broker lifecycle declarations: `kcs_bmc_handle_event()`, `kcs_bmc_add_device()`, `kcs_bmc_remove_device()`.

## Control flow
- Low-level drivers populate `struct kcs_bmc_device` with one of these ops tables and then call `kcs_bmc_add_device()`.
- The broker later uses the I/O callbacks to service generic register helpers and client event dispatch.

## Dependencies
- Base KCS definitions from `kcs_bmc.h` and IRQ return types.

## Integration points
- Implemented by SoC-specific files like the Aspeed and NPCM7xx drivers.
- Consumed by `kcs_bmc.c` to stay independent of any one register-access mechanism.

## Risks
- The contract assumes byte-granular, side-effect-safe register accesses; incorrect provider implementations can break every consumer.
- No explicit error returns exist for the byte I/O callbacks, so failed hardware access is often only observable through warnings.

## Test/build signals
- Build signal is the clear split between provider ops and broker logic.
- Runtime signal is indirect: functioning interrupt masks and register helpers prove the ops table is correct.
