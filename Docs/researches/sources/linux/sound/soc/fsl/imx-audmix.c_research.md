# Research: sources/linux/sound/soc/fsl/imx-audmix.c

## Purpose
`imx-audmix.c` is an ASoC machine driver that builds a dynamic card around the NXP AUDMIX block and its SAI endpoints. It creates frontend DAI links for external SAI streams, backend links into AUDMIX, and DAPM routes tying playback and capture paths together.

## Important APIs/Data Structures
- `struct imx_audmix` holds the card, generated DAI links, codec configuration prefixes, DAPM routes, and related platform devices.
- FE ops `imx_audmix_fe_startup()` and `imx_audmix_fe_hw_params()` constrain channels/formats and configure SAI format, clock direction, and 8-slot 32-bit TDM.
- BE op `imx_audmix_be_hw_params()` configures AUDMIX backend format for playback.
- `imx_audmix_probe()` parses the parent AUDMIX node's `dais` phandles and constructs links/routes.

## Control Flow
Probe starts from the parent AUDMIX device node, verifies the expected number of `dais`, allocates one extra output/capture path, and creates twice that number of DAI links: dynamic FE links using the SAI CPU DAIs and no-PCM BE links using the AUDMIX DAI names. It assigns name prefixes for each SAI, creates DAPM routes depending on whether the path is playback or capture, fills an `snd_soc_card`, and registers it. At stream startup and hw_params, the FE path enforces AUDMIX-compatible channel/format constraints and programs the CPU DAI as DSP_A TDM.

## Dependencies
- Depends on OF phandles in the parent AUDMIX node, `FSL_AUDMIX_MAX_DAIS`, `FSL_AUDMIX_FORMATS`, and SAI clock IDs from `fsl_sai.h`.
- Uses ASoC card, DAI link, dummy codec, DAPM route, and DPCM frontend/backend conventions.
- Uses the generic DMAengine PCM platform through CPU/platform equality on FE links.

## Integration Points
- Integrates SAI DAIs with the AUDMIX hardware DAI.
- Registers as platform driver `"imx-audmix"` with `snd_soc_pm_ops`.
- Routes `"SAI-Playback"` and `"SAI-Capture"` widgets to AUDMIX playback/capture endpoints via generated name prefixes.

## Risks
- The driver expects exactly `FSL_AUDMIX_MAX_DAIS` phandles; malformed DT prevents card registration.
- Name arrays are indexed by generated DAI count and assume the current topology shape.
- FE TDM masks use `BIT(channels) - 1`, so unsupported channel counts must be blocked by constraints.

## Test/Build Signals
- Build requires the FSL AUDMIX and SAI headers and ASoC core.
- Runtime signals include a registered `"imx-audmix"` card, generated FE/BE DAI links, and successful playback/capture through the AUDMIX mixer.
- Test coverage should include DT parsing failures, channel/format constraints, FE/BE hw_params, and suspend/resume through `snd_soc_pm_ops`.
