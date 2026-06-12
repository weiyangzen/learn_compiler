# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_afmt.c

## Purpose
`amdgpu_afmt.c` provides HDMI audio clock regeneration values for AMDGPU display audio. It returns predefined CTS/N values for common pixel clocks and calculates values for uncommon clocks.

## Important APIs/Data Structures
- `struct amdgpu_afmt_acr` is defined in `amdgpu.h` and contains pixel clock plus N/CTS pairs for 32 kHz, 44.1 kHz, and 48 kHz audio.
- `amdgpu_afmt_predefined_acr[]` stores known-good values for common HDMI pixel clocks.
- Public API `amdgpu_afmt_acr(uint32_t clock)` returns the ACR tuple for a pixel clock.
- Internal helper `amdgpu_afmt_calc_cts()` computes CTS/N using `gcd()`.

## Control Flow
`amdgpu_afmt_acr()` scans the predefined table for an exact clock match and returns it when found. If the clock is not predefined, it calls `amdgpu_afmt_calc_cts()` three times for 32000, 44100, and 48000 Hz. The helper starts from safe large values, reduces by greatest common divisor, scales to a close larger N value, warns if N is outside spec guidance, and stores N/CTS.

## Dependencies
The file depends on Linux HDMI-related headers, `linux/gcd.h`, DRM debug logging, and `amdgpu.h` for `struct amdgpu_afmt_acr`. It is included in the AMDGPU core object list through the Makefile.

## Integration Points
Display audio setup code calls `amdgpu_afmt_acr()` when programming HDMI/AFMT audio timing registers. The output feeds hardware configuration for audio sample-rate synchronization over HDMI-like links.

## Risks
- Exact-match lookup means near-equivalent clocks not in the table fall back to calculated values.
- Calculated values can be outside recommended spec ranges and only emit warnings.
- The function assumes `clock` is in kHz based on table values and calculation multiplying by 1000; callers must pass matching units.
- Any change to `struct amdgpu_afmt_acr` in `amdgpu.h` must stay aligned with table initializers.

## Test/Build Signals
Build signal is successful compilation of `amdgpu_afmt.o`. Runtime signals include correct HDMI audio on common modes, no unexpected ACR warnings for normal clocks, and stable audio playback on modes that require calculated CTS/N values.
