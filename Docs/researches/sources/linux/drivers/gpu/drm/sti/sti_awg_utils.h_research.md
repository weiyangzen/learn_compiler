# Research: sources/linux/drivers/gpu/drm/sti/sti_awg_utils.h

## Purpose
Declares the STi AWG code-generation interface and timing parameter structures.

## Important APIs/data structures
Defines `AWG_MAX_INST`, `awg_code_generation_params`, `awg_timing`, and the prototype for `sti_awg_generate_code_data_enable_mode()`.

## Control flow
Callers provide a RAM-code buffer plus current instruction offset and timing values for active/blanking/trailing lines and pixels. The C implementation fills encoded AWG instructions into the supplied buffer.

## Dependencies
Includes Linux integer types only, keeping the interface lightweight.

## Integration points
Included by `sti_awg_utils.c` and any STi DRM code that needs to generate AWG data-enable firmware.

## Risks
The header does not encode the required size of `ram_code` beyond `AWG_MAX_INST`; callers must allocate and initialize it correctly. Timing values are trusted by the generator.

## Test/build signals
Compile coverage comes from STi DRM builds. Runtime validation requires generated instruction streams accepted by the AWG hardware path.
