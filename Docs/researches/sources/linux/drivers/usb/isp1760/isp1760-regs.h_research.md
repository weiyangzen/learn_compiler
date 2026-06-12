# Research: sources/linux/drivers/usb/isp1760/isp1760-regs.h

## Purpose
Centralizes register offsets, bit masks, endpoint interrupt macros, and regmap-field enum indexes for ISP1760/ISP1761/ISP1763 host and device controller blocks.

## Important APIs/Data Structures
Defines host register offsets for ISP1760/1761 and ISP1763, including EHCI command/status, PTD maps, hardware mode, reset, buffer status, memory, interrupt, and OTG-control registers. `enum isp176x_host_controller_fields` indexes host regmap fields. Defines device-controller register offsets, interrupt bits such as `ISP176x_DC_IEP0SETUP` and `DC_IEPRXTX(n)`, endpoint type constants, and `enum isp176x_device_controller_fields`.

## Control Flow
There is no executable control flow. `isp1760-core.c` maps enum entries to chip-specific `REG_FIELD()` definitions, while HCD and UDC code use enum names and offsets to avoid embedding all variant details at call sites.

## Dependencies
Uses Linux `BIT()` semantics through including code and plain C preprocessor definitions. Consumers depend on regmap-field enum order staying stable relative to arrays in `isp1760-core.c`.

## Integration Points
Included by all ISP1760 implementation headers and source files. It forms the hardware ABI vocabulary for core reset, HCD PTD scheduling/root hub handling, and UDC endpoint/control interrupt handling.

## Risks
Enum ordering is critical: a mismatch with `isp1760_hc_reg_fields[]`, `isp1763_hc_reg_fields[]`, `isp1761_dc_reg_fields[]`, or `isp1763_dc_reg_fields[]` causes wrong-register access. ISP1763 has different address stride and 16-bit data behavior, so using ISP1760 offsets on ISP1763 would corrupt access. Interrupt bit macros assume endpoint numbering layout used by the UDC IRQ loop.

## Test/Build Signals
Build signals are successful field-array sizing with `HC_FIELD_MAX` and `DC_FIELD_MAX`. Runtime signals include passing scratch tests, correct interrupt status clearing, PTD map behavior, and valid UDC chip-ID reads.
