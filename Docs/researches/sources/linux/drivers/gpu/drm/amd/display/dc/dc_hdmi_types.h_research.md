# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_hdmi_types.h

## Purpose
This header defines HDMI and DP-to-HDMI adapter constants and SCDC register layouts used by AMD DC link and sink-management code.

## Important APIs/Data Structures
- DP-to-HDMI adapter constants include `DP_ADAPTOR_TYPE2_SIZE`, register offsets, adapter ID, and TMDS clock limits.
- `struct dp_hdmi_dongle_signature_data` models a dongle signature block.
- HDMI SCDC register addresses are defined for sink/source version, update flags, TMDS config, scrambler status, status flags, error detection, manufacturer OUI, and device ID.
- Unions such as `hdmi_scdc_update_read_data`, `hdmi_scdc_status_flags_data`, `hdmi_scdc_ced_data`, `hdmi_scdc_manufacturer_OUI_data`, and `hdmi_scdc_device_id_data` overlay raw SCDC bytes with named fields.

## Control Flow
There is no runtime flow. Link code reads or writes SCDC/DDC bytes and interprets them through these constants and unions to configure scrambling, TMDS bit clock ratio, error detection, and dongle limits.

## Dependencies
The header is standalone apart from fixed-width integer types available through surrounding DC includes. It is consumed by HDMI link-detection, dongle, and SCDC helper code.

## Integration Points
It bridges HDMI 2.0 SCDC register space, DP dual-mode adapter probing, and DC link validation. The TMDS limits feed mode validation and the SCDC fields feed high-bandwidth HDMI setup.

## Risks
Register offsets and bitfields must match HDMI/SCDC and adapter specs. Incorrect clock limits can reject valid modes or allow unsupported modes, while SCDC field mistakes can leave scrambling or error detection misconfigured.

## Test/Build Signals
Build signals are include compatibility in HDMI paths. Runtime signals include successful 4K/high-TMDS HDMI modes, correct scrambling status, SCDC error counters, and accurate DP-to-HDMI dongle capability detection.
