# Research: sources/linux/sound/soc/codecs/lpass-macro-common.c

## Purpose
Provides shared helpers for Qualcomm LPASS macro codec drivers. This file centralizes optional power-domain attachment for macro/dcodec domains and a global codec-version value used by macro subdrivers.

## Important APIs/Data Structures
`lpass_macro_pds_init()` allocates `struct lpass_macro`, attaches named power domains `macro` and `dcodec`, and resumes them. `lpass_macro_pds_exit()` releases those domains. `lpass_macro_set_codec_version()` and `lpass_macro_get_codec_version()` protect the global `lpass_codec_version` with `lpass_codec_mutex`. All four functions are exported with `EXPORT_SYMBOL_GPL`.

## Control Flow
Power-domain initialization first exits early with `NULL` if the device has no `power-domains` property. If present, it allocates state, attaches/resumes the `macro` domain, then attaches/resumes the `dcodec` domain. Each failure path unwinds only the resources acquired so far. Exit checks for a non-NULL pointer and then runtime-puts and detaches both domains. Codec-version setters/getters lock, update/read the static enum, and unlock.

## Dependencies
Depends on device tree helpers, device-managed allocation, generic PM domains, runtime PM, mutexes, module infrastructure, and declarations from `lpass-macro-common.h`.

## Integration Points
LPASS macro drivers call `lpass_macro_pds_init()` during probe and normally register `lpass_macro_pds_exit_action()` through devres for cleanup. `lpass-rx-macro.c` uses `lpass_macro_get_codec_version()` to select register strides, defaults, access tables, and DAPM/control variants. Other macro drivers can set the shared version once platform discovery determines the codec generation.

## Risks
The codec version is a single process-global value, so multiple LPASS macro instances depend on consistent initialization ordering and compatible hardware assumptions. `lpass_macro_pds_exit()` assumes both domain pointers are valid when `pds` is non-NULL, which matches successful init but would not tolerate a partially constructed object passed manually. If `power-domains` exists but one named domain is missing, probe fails rather than falling back.

## Test/Build Signals
Build signals are successful GPL symbol exports and inclusion by LPASS macro drivers. Runtime signals include successful attachment/resume of `macro` and `dcodec` domains when present, clean unwind on domain errors, and macro drivers observing the expected codec version through the exported getter.
