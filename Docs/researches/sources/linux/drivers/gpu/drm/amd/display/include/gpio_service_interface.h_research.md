# Research: sources/linux/drivers/gpu/drm/amd/display/include/gpio_service_interface.h

## Purpose
Declares the service-level GPIO factory and management API. It is the boundary between display components needing pins and the DCE-specific GPIO implementation that creates IRQ, DDC, generic mux, and ordinary GPIO objects.

## Important APIs/data structures
The header forward-declares `struct gpio_service` and declares creation/destruction functions for the service, generic GPIO, IRQ GPIO, generic mux GPIO, and DDC handles. It also declares IRQ source mapping, HPD filtering, mux setup, generic pin info lookup, and DDC open/change/config/close helpers.

## Control flow
Typical flow is `dal_gpio_service_create()` with DCE version/environment/context, then creation of GPIO or DDC handles. Created handles are configured/opened, used through `gpio_interface.h` or DDC helpers, then destroyed. IRQ helpers map GPIO IRQ handles to `dc_irq_source` values and configure HPD filtering.

## Dependencies
Includes `gpio_types.h`, `gpio_interface.h`, and `hw/gpio.h`. It depends on DC context, DCE version/environment, IRQ source enums, and DDC/GPIO hardware implementation types.

## Integration points
Connects BIOS/object pin metadata, interrupt service, link detection, DDC/AUX access, HPD handling, and generic mux programming. It is the factory layer consumed by display core construction and link services.

## Risks
Wrong DCE version/environment selection can create incompatible pin implementations. IRQ source translation depends on offset/mask correctness. DDC open/config ordering matters because AUX/I2C/polling modes share physical lines.

## Test/build signals
Compilation validates that hardware GPIO backends provide compatible constructors. Runtime checks should cover service creation per ASIC generation, DDC mode switching, HPD filter programming, IRQ source mapping, and destruction paths.
