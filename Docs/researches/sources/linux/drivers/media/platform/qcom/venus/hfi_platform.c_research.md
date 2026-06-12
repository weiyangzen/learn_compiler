# Research: sources/linux/drivers/media/platform/qcom/venus/hfi_platform.c

## Purpose
`hfi_platform.c` is the dispatch layer that selects HFI platform operations by HFI version and exposes common wrappers for codec frequency data and codec masks. It keeps version-specific tables in separate files while presenting one API to parser, helper, and power-management code.

## Important APIs/Data Structures
The exported functions are `hfi_platform_get()`, `hfi_platform_get_codec_vpp_freq()`, `hfi_platform_get_codec_vsp_freq()`, `hfi_platform_get_codec_lp_freq()`, and `hfi_platform_get_codecs()`. The selected object is `struct hfi_platform`, whose callbacks are declared in `hfi_platform.h`.

`hfi_platform_get()` maps `HFI_VERSION_4XX` to `hfi_plat_v4` and `HFI_VERSION_6XX` to `hfi_plat_v6`; other versions return `NULL`.

## Control Flow
Each frequency wrapper resolves the platform for the supplied version, checks for the corresponding callback, and returns zero if no platform or data is available. `hfi_platform_get_codecs()` resolves the platform from `core->res->hfi_version`, invokes its `codecs` callback when present, and then applies an Iris2.1-specific VP8 mask-out.

## Dependencies
The file depends on `hfi_platform.h`, `core.h`, HFI version constants, platform exports from `hfi_platform_v4.c` and `hfi_platform_v6.c`, and platform-detection helpers such as `IS_IRIS2_1()`.

## Integration Points
`hfi_parser.c` uses `hfi_platform_get()` and `hfi_platform_get_codecs()` to load static capabilities. Helper code can query VPP, VSP, and low-power frequencies for per-instance clock data. Power management uses those per-instance frequencies when calculating OPP votes and codec-core placement.

## Risks
The VSP wrapper checks `plat->codec_vpp_freq` before calling `plat->codec_vsp_freq`; if a platform ever supplies VSP without VPP, the call would be skipped incorrectly. Missing platform support for a version causes static platform parsing to fail and leaves parsing dependent on firmware blobs. Codec masks are post-filtered for Iris2.1, so new platform quirks need to be reflected here or in the platform callback.

## Test/Build Signals
Build signals are successful references to `hfi_plat_v4` and `hfi_plat_v6`. Runtime signals include nonzero codec masks, populated static capabilities on v4/v6, and nonzero frequency votes for supported codecs. A zero frequency on a valid stream or missing codec enumeration points at platform dispatch or table issues.
