# Research: sources/linux/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-common.h

## Purpose
This header defines shared constants, colorimetry policy, entity state, register access wrappers, and entity init/release prototypes for the STM32 DCMIPP driver. It is the internal contract between the DCMIPP core and its input, byteproc, and bytecap entities.

## Important APIs and Data Structures
- Frame limits and default dimensions are defined by `DCMIPP_FRAME_MAX_WIDTH`, `DCMIPP_FRAME_MAX_HEIGHT`, minimum values, and default 640x480 size.
- Default colorimetry constants and `dcmipp_colorimetry_clamp()` normalize invalid or default colorspace, YCbCr encoding, quantization, and transfer function fields.
- `struct dcmipp_ent_device` represents one media topology entity, including media entity/pads, input bus config, bus type, and optional IRQ handler/thread callbacks.
- `dcmipp_pads_init()` and `dcmipp_ent_sd_register()`/`dcmipp_ent_sd_unregister()` are common entity setup helpers.
- `reg_read`, `reg_write`, `reg_set`, and `reg_clear` wrap relaxed MMIO with debug logging.
- Entity init/release prototypes expose input, byteproc, and bytecap construction to the core driver.

## Control Flow
The core driver allocates an array of `struct dcmipp_ent_device *` and calls the entity init functions declared here. Entity files use the shared limits and colorimetry macro during format negotiation. Register wrappers are used by entities to program DCMIPP blocks using their private object as the first argument. The shared IRQ handler in core reads each entity's stored callbacks from `struct dcmipp_ent_device`.

## Dependencies
The header depends on interrupt types, allocation helpers, media-device APIs, V4L2 device/subdevice/fwnode definitions, and MMIO helpers visible through included kernel headers in consumers.

## Integration Points
All DCMIPP implementation files include this header. It connects `dcmipp-core.c` to entity constructors, connects `dcmipp-common.c` to declarations, and gives input/byteproc/bytecap shared register and format policies.

## Risks
The `dcmipp_colorimetry_clamp()` macro modifies caller-provided format objects in place; callers must pass compatible structs containing the expected fields. The register macros assume the first argument has `dev` and `regs` members; this convention is not type-checked. Shared frame limits apply to all entities, so hardware blocks with narrower constraints would need extra validation.

## Test and Build Signals
Compile success across all DCMIPP files validates the implicit register-wrapper object shape and entity prototypes. Runtime signals include consistent default colorimetry across subdevices and capture node, coherent frame-size bounds in enumeration, and IRQ dispatch only to callbacks stored in initialized `dcmipp_ent_device` objects.
