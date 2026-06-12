# Research: sources/linux/sound/soc/fsl/fsl_audmix.c

## Purpose

This file implements the NXP AUDMIX ASoC DAI driver. It exposes two playback input DAIs and one capture output DAI, ALSA controls for mixer routing and attenuation, DAI format validation, active-TDM tracking, regmap access, optional child card registration, and runtime PM for the AUDMIX IP block.

## Important APIs and Data Structures

- `fsl_audmix_enum` defines ALSA enum controls for mixer clock source, output source, output width, error masks, sync configuration, and attenuation direction/enables.
- `struct fsl_audmix_state` and `prms` encode valid output-source transitions and required active TDM inputs.
- `fsl_audmix_state_trans()` enforces active-TDM prerequisites and optionally switches mix clock during output-source transitions.
- `fsl_audmix_put_mix_clk_src()` and `fsl_audmix_put_out_src()` are custom control put handlers that validate current and target TDM activity before updating registers.
- `fsl_audmix_snd_controls` exposes mixer and attenuation controls.
- `fsl_audmix_dai_set_fmt()` accepts DSP_A plus supported clock-provider and polarity combinations, and programs output clock polarity.
- `fsl_audmix_dai_trigger()` tracks active playback TDM DAIs in `priv->tdms`.
- `fsl_audmix_dai` declares two 8-channel playback DAIs and one 8-channel capture DAI.
- Probe creates regmap, obtains `ipg` clock, registers component/DAIs, and optionally registers an `imx-audmix` platform card when the `dais` property exists.

## Control Flow

Probe maps registers, creates a regmap with defaults, gets `ipg`, initializes the spinlock, enables runtime PM, and registers the ASoC component with three DAIs. If the node contains `dais`, it also registers a companion `imx-audmix` platform device. During playback trigger, DAI id 0 or 1 is marked active/inactive under a spinlock. Mixer control updates read current `FSL_AUDMIX_CTR`, validate that necessary TDM inputs are started, then update the relevant fields. Runtime resume enables `ipg`, exits cache-only mode, marks the cache dirty, and syncs; suspend enters cache-only mode and disables `ipg`.

## Dependencies

The file depends on Linux clk, regmap through ASoC component register helpers, runtime PM, platform device APIs, ASoC controls/DAIs, and local register definitions in `fsl_audmix.h`. It also integrates with an optional `imx-audmix` card driver by registering a child platform device.

## Integration Points

- Device-tree compatibles `fsl,imx8qm-audmix` and `fsl,imx952-audmix` bind this driver.
- Audio graph card can bind directly when no `dais` property exists; otherwise the driver creates `imx-audmix`.
- ALSA mixer controls write the AUDMIX control and attenuation registers.
- DAI format negotiation with connected TDM blocks must use DSP_A and supported clock polarity/provider modes.
- Active-TDM state from playback DAIs gates routing changes.

## Risks

- `priv->tdms` is protected during trigger updates but read without the spinlock in control paths, so control/trigger races can observe transient active-state changes.
- Output source transitions can fail if userspace changes controls before starting the required TDM streams; this is intentional but may surprise generic mixer tooling.
- Capture triggers are ignored for active-state tracking, matching the output DAI role; changing DAI roles requires revisiting this assumption.
- `FSL_AUDMIX_MAX_DAIS` in the header is 2 while this file declares three DAI drivers; consumers should not infer array size from that macro without review.
- Optional child platform registration must be unregistered on remove; probe error paths disable PM but do not need to unregister unless child creation succeeded.

## Test and Build Signals

- Build should include ASoC control APIs and `fsl_audmix.h`.
- Runtime tests should cover DAI format negotiation, starting/stopping both playback DAIs, switching output source among Disabled/TDM1/TDM2/Mixed, attenuation controls, optional `dais` child-card path, and suspend/resume register restore.
- Expected failure logs include invalid state transition messages such as requiring both TDMs, missing IPG clock, and ASoC DAI registration errors.
