# Research: sources/linux/sound/soc/codecs/rt-sdw-common.h

## Purpose
`rt-sdw-common.h` declares constants, control-helper macros, and function prototypes shared by Realtek SoundWire/SDCA codec drivers. It is the public companion to `rt-sdw-common.c`.

## Important APIs/Data Structures
The header defines SDCA function numbers for jack codec, mic array, HID, and amplifier entities, plus Realtek SDCA control IDs for selected mode, detected mode, HID current owner, and HID message offset. `struct rt_sdca_dmic_kctrl_priv` carries register base, channel count, maximum value, and inversion flag for DMIC control callbacks. `RT_SDCA_PR_VALUE`, `RT_SDCA_FU_CTRL`, and `RT_SDCA_EXT_TLV` build ALSA mixer-control private values and control declarations. Function prototypes expose Realtek indexed register helpers, button decoding, headset detection, and HID button detection.

## Control Flow
This header has no runtime flow by itself. Its macros generate static ALSA control initializers that later call codec-provided info/get/put handlers with an encoded `rt_sdca_dmic_kctrl_priv` private value. The function prototypes define the helper calls implemented in `rt-sdw-common.c`.

## Dependencies
The header assumes ALSA control types and access flags are available in including codec files. Its implementation counterpart depends on SoundWire SDCA and regmap APIs, but this header intentionally keeps only shared constants, macros, and prototypes.

## Integration Points
Realtek SoundWire codec drivers include this header when defining SDCA mixer controls, vendor-indexed register accesses, jack detection, and button-event handling. The entity/control constants are paired with `SDW_SDCA_CTL()` calls in the C implementation and in codec-specific drivers.

## Risks
`RT_SDCA_PR_VALUE` creates a compound literal and casts its address to `unsigned long`; this is suitable for static control initializers but should not be reused in contexts where the pointed object would not have static lifetime. Control macros assume callback signatures compatible with ALSA kcontrol callbacks. Constants must remain aligned with SDCA/Realtek firmware expectations or jack and HID access will read/write the wrong controls.

## Test/Build Signals
Build validation is successful compilation of Realtek SDCA codec drivers using `RT_SDCA_FU_CTRL` or `RT_SDCA_EXT_TLV`, with no type mismatches in private values or callbacks. Runtime validation comes from working SDCA mixer controls, correct jack selected/detected mode behavior, and button events decoded through the exported helpers.
