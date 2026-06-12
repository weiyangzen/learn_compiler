# Research: sources/linux/drivers/gpu/drm/sun4i/sun8i_ui_scaler.h

## Purpose
This header defines UI scaler register offsets, fixed-point constants, size packing, control bits, and public scaler setup APIs.

## Important APIs/Data Structures
Key constants include `DE2_UI_SCALER_UNIT_SIZE`, `DE3_UI_SCALER_UNIT_SIZE`, `SUN8I_UI_SCALER_SCALE_MIN`, `SUN8I_UI_SCALER_SCALE_MAX`, `SUN8I_UI_SCALER_SCALE_FRAC`, `SUN8I_UI_SCALER_PHASE_FRAC`, and `SUN8I_UI_SCALER_COEFF_COUNT`. Register macros cover GSU control, sizes, steps, phases, and horizontal coefficients.

## Control Flow
The header has no control flow. It defines the addressing and numeric contract consumed by `sun8i_ui_scaler.c` and UI layer atomic update logic.

## Dependencies
It includes `sun8i_mixer.h` for layer and mixer definitions. The exported functions consume `struct sun8i_layer *` and standard integer dimensions/scale/phase values.

## Integration Points
The UI layer uses these APIs to configure hardware scaling. Atomic plane checks use the min/max scaling constants to tell DRM helper validation what range the hardware can accept.

## Risks
The comments state that min/max scale macros assume DRM 16 fractional bits, while the scaler itself uses 20 fractional bits internally. Mixing these representations is a common source of subtle bugs.

## Test/Build Signals
Compilation verifies the function declarations and macros. Runtime tests should verify the advertised scale range matches hardware behavior and that size packing uses width/height minus one as expected.
