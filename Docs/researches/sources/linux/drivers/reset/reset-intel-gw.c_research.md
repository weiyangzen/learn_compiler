# Research: sources/linux/drivers/reset/reset-intel-gw.c

## Purpose
This file implements reset control for Intel Gateway SoC RCU blocks, including XRX200 and LGM variants.

## Important APIs/data structures
`struct intel_reset_soc` describes reset count, reset-cell count, and legacy status offset behavior. `struct intel_reset_data` stores regmap, device, variant data, and reset controller. Encoded reset IDs contain request register offset, request bit, and status bit fields.

## Control flow
Probe maps the RCU MMIO resource, initializes a regmap, selects variant data, sets custom OF translation, registers the controller, and registers a restart handler. Assert/deassert update the request register and poll status. Status reads the encoded status register and bit.

## Dependencies
The driver depends on OF, `HAS_IOMEM`, regmap MMIO, platform bus, polling helpers, restart-handler APIs, and reset-controller APIs.

## Integration points
OF compatibles are `intel,rcu-lgm` and `intel,rcu-xrx200`. Device-tree reset specifiers are interpreted by `intel_reset_xlate()` according to the variant's cell count.

## Risks
Reset ID encoding is compact and variant-sensitive. Polling status after request writes can timeout if hardware does not reflect the expected bit state. The restart handler writes through the same RCU regmap.

## Test/build signals
Built by `CONFIG_RESET_INTEL_GW`. The driver registers at `postcore_initcall`; successful probe requires MMIO mapping, regmap initialization, and reset-controller registration.
