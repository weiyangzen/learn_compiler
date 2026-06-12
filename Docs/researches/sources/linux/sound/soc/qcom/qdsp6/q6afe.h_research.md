# Research: sources/linux/sound/soc/qcom/qdsp6/q6afe.h

## Purpose
`q6afe.h` is the public interface for the legacy QDSP6 Audio Front End driver. It defines AFE port limits, LPASS clock identifiers, channel limits, endpoint configuration structs, and the exported functions that other qdsp6 ASoC drivers use to prepare, start, stop, and clock AFE ports.

## Important APIs and Data Structures
The header declares the opaque `struct q6afe_port` and config types `q6afe_hdmi_cfg`, `q6afe_slim_cfg`, `q6afe_i2s_cfg`, `q6afe_tdm_cfg`, `q6afe_cdc_dma_cfg`, `q6afe_usb_cfg`, and `q6afe_port_config`.

The primary APIs are `q6afe_port_get_from_id()`, `q6afe_port_start()`, `q6afe_port_stop()`, `q6afe_port_put()`, `q6afe_get_port_id()`, and per-transport prepare helpers. Clock-facing APIs include `q6afe_port_set_sysclk()`, `q6afe_set_lpass_clock()`, `q6afe_vote_lpass_core_hw()`, and `q6afe_unvote_lpass_core_hw()`.

Constants cover MI2S, PCM, TDM, MCLK, and codec macro clock IDs, clock attributes, LPASS clock roots, and maximum channel counts. `Q6AFE_CMAP_INVALID` marks invalid channel map entries.

## Control Flow
This header itself has no runtime control flow. It establishes the contract that a client obtains a port, fills a config struct, calls the matching prepare helper, starts and stops the port, then drops the reference. Clock users set or vote clocks through the exported helper functions.

## Dependencies
The header includes `../common.h` for LPASS port ID constants and depends on kernel integer types through transitive includes in the including files. The declared functions are implemented in `q6afe.c` and used by ASoC front/back-end drivers and clock glue.

## Integration Points
Legacy AFE back-end DAI implementations include this header to configure hardware-facing ports. The shared LPASS clock provider can call the AFE clock and vote helpers when its descriptor is wired to AFE operations. Device-tree IDs from `qcom,q6afe` and `qcom,q6dsp-lpass-ports` ultimately map into the port IDs accepted by this API.

## Risks
The header duplicates several PCM channel constants also defined in common DSP headers, so include order and semantic drift can matter. Many clock IDs are raw DSP ABI numbers; changing them breaks firmware communication. `q6afe_port_config` is a struct containing all config structs rather than a C union, while the implementation uses an internal union, so callers should use the specific typed prepare functions instead of relying on layout.

## Test and Build Signals
Build signals are clean inclusion from all qdsp6 ASoC users, matching exported symbol prototypes from `q6afe.c`, and no conflicting channel/clock constant definitions. Runtime validation is indirect through successful AFE port start/stop and clock operations.
