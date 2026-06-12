# Research: sources/linux/drivers/char/ipmi/kcs_bmc.h

## Purpose
Defines the core data model for a BMC-side KCS channel: status/event bit constants, register layout, and the base `struct kcs_bmc_device` shared by hardware and client layers.

## Important APIs/data structures
- Event bits: `KCS_BMC_EVENT_TYPE_OBE`, `KCS_BMC_EVENT_TYPE_IBF`.
- Status bits: `KCS_BMC_STR_OBF`, `KCS_BMC_STR_IBF`, `KCS_BMC_STR_CMD_DAT`.
- `struct kcs_ioreg`: identifies the input-data, output-data, and status register offsets.
- `struct kcs_bmc_device`: device registry node holding `struct device *`, channel number, register map, ops table, spinlock, and currently attached client.

## Control flow
- The header itself has no executable flow; it defines the shared object model that low-level drivers populate and client drivers consume.
- The embedded lock/client fields show that interrupt-time dispatch and single-client arbitration are part of the design.

## Dependencies
- Linux list support and forward declarations for device/client ops.

## Integration points
- Included by the common broker, hardware backends, and consumer drivers.
- Its register-offset model lets SoC drivers abstract whether registers are port-style or regmap-backed.

## Risks
- The header does not encode lifetime rules; callers must coordinate when `client` and `ops` become valid.
- Register definitions are intentionally minimal, so protocol-specific state must live in higher layers.

## Test/build signals
- Build signal is broad inclusion across the KCS BMC subsystem.
- Runtime observability comes indirectly through consumers reading/writing the declared register fields and status bits.
