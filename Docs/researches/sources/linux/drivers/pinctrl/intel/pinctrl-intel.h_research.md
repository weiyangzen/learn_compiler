# Research: sources/linux/drivers/pinctrl/intel/pinctrl-intel.h

## Purpose

This header defines the public contract between Intel pinctrl descriptor drivers and the shared Intel pinctrl/GPIO core. It contains the SoC data structures, helper macros, feature flags, private driver state declaration, and exported function prototypes used by platform-specific files.

## Important APIs/Data Structures

- `struct intel_pingroup` wraps generic `struct pingroup` with either a single hardware mode or per-pin mode array.
- `struct intel_function` wraps generic `struct pinfunction`.
- `struct intel_padgroup` describes a hardware GPP: interrupt register number, pin base, size, GPIO base, and core-assigned PAD_OWN register number.
- GPIO base sentinel values include `INTEL_GPIO_BASE_ZERO`, `INTEL_GPIO_BASE_NOMAP`, and `INTEL_GPIO_BASE_MATCH`.
- `struct intel_community` describes one hardware community, including BAR number, register offsets, feature flags, pin range, fixed-size or explicit GPP layout, optional pad map, optional IRQ count, optional ACPI OpRegion space, and core-filled register pointers.
- `struct intel_pinctrl_soc_data` is the top-level SoC descriptor consumed by `intel_pinctrl_probe()`.
- `struct intel_pinctrl` is the core driver's private runtime state.
- Macros `INTEL_GPP`, `INTEL_COMMUNITY_GPPS`, `INTEL_COMMUNITY_SIZE`, `PIN_GROUP`, `PIN_GROUP_GPIO`, and `FUNCTION` reduce boilerplate in descriptor files.

## Control Flow

The header itself has no runtime control flow. It shapes the flow by requiring descriptor drivers to provide `intel_pinctrl_soc_data`, then call one of the probe helpers. The core copies community templates, fills runtime-only fields, and registers pinctrl/GPIO/IRQ objects based on the structures defined here.

## Dependencies

The header depends on Linux array, bit, GPIO, IRQ, PM, pinctrl, and spinlock types. Descriptor drivers include it to build static data. The core implementation includes it for all object definitions and exported APIs.

## Integration Points

The main integration point is the SoC descriptor ABI used by all `PINCTRL_INTEL` drivers. Descriptor files select either explicit variable-size GPPs or generated fixed-size GPPs. Pinmux-capable files use `PIN_GROUP()` and `FUNCTION()` so the core's generic pinmux callbacks can expose named functions. GPIO range registration uses `intel_gpio_add_pin_ranges()`.

## Risks

Because this is a shared contract, changes have broad blast radius. Macro semantics matter: `PIN_GROUP()` uses compile-time selection to distinguish scalar mode values from mode arrays, so unusual expressions may misclassify modes. `INTEL_PINCTRL_MAX_GPP_SIZE` constrains GPP size to 32; descriptor tables exceeding it fail probe. Sentinel GPIO base values must remain distinct from valid GPIO bases. Runtime fields in `struct intel_community` are reserved for the core and should not be pre-filled by descriptor drivers.

## Test/Build Signals

Build signals include successful compilation of all Intel descriptor drivers and no namespace/prototype mismatches. Structure changes should be validated by building representative drivers using explicit GPPs, fixed-size communities, mux groups, and UID-based match arrays. Runtime validation is indirect: if descriptor data produces correct pinctrl, GPIO, IRQ, and PM behavior through `pinctrl-intel.c`, this contract is coherent.
