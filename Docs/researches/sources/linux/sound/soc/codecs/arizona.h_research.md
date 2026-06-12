# Research: sources/linux/sound/soc/codecs/arizona.h

## Purpose

This header defines the shared public interface for Arizona-class ASoC codec support. It supplies constants, common state structures, DAPM/control helper macros, exported control tables, clock/FLL APIs, DAI operation declarations, notifier helpers, and jack/audio platform-data entry points consumed by chip-specific Arizona codec files.

## Important APIs/Data Structures

- Clock IDs and sources are defined for SYSCLK, ASYNCCLK, OPCLK, ASYNC_OPCLK, MCLKs, FLLs, BCLKs, LRCLKs, and SLIMCLK.
- `struct arizona_dai_priv` tracks the selected clock and rate constraint list for one DAI.
- `struct arizona_priv` is the per-codec ASoC state container. It embeds ADSP cores, the parent `struct arizona`, DAI state, input/output DAPM transition counters, DVFS state, jack detection state, microphone/headphone delayed work, regulators, GPIO descriptors, and detection result caches.
- `struct arizona_fll` describes one FLL instance, including parent device, register base, VCO multiplier, current output, reference/sync sources and rates, and diagnostic names.
- Macros such as `ARIZONA_MIXER_CONTROLS`, `ARIZONA_MUX_ENUMS`, `ARIZONA_DSP_WIDGETS`, `ARIZONA_DSP_ROUTES`, `ARIZONA_EQ_CONTROL`, and `ARIZONA_LHPF_CONTROL` generate common ALSA controls, widgets, and routes.

## Control Flow

The header is declarative, but it shapes driver control flow by standardizing how chip drivers instantiate common widgets and controls. A codec driver includes this header, allocates/fills `struct arizona_priv`, initializes DAIs and DVFS, selects exported DAI ops, and calls exported helpers from `arizona.c` during probe. Runtime paths then enter the exported event, clock, FLL, EQ, LHPF, and jack helpers declared here.

Inline notifier helpers wrap `blocking_notifier_chain_register()` and unregister calls. They derive the parent `struct arizona` from the component driver data and set the callback in the caller-provided notifier block.

## Dependencies

The header depends on Linux completion/notifier types, `linux/mfd/arizona/core.h`, ALSA SoC types, and `wm_adsp.h`. Many macros depend on Arizona register definitions supplied by the MFD core headers. Jack-related declarations assume matching implementation in Arizona jack support files outside this work item.

## Integration Points

The main integration point is between chip-specific Arizona codec drivers and the shared implementation in `arizona.c`. Machine drivers see the result through standardized ALSA controls and DAI ops. ADSP widgets and rate controls bridge Arizona codecs with the Wolfson DSP framework. The notifier helpers expose codec events such as voice trigger to sibling subsystems.

## Risks

The macros generate large sets of controls/routes from register bases, so an incorrect base register in a chip driver can silently wire many controls to the wrong registers. `struct arizona_priv` is broad and shared across jack, DAPM, clock, and DSP code, so initialization order matters. The notifier helpers assume component driver data is an initialized `struct arizona_priv`. Constants such as `ARIZONA_MAX_DAI`, `ARIZONA_MAX_ADSP`, and mixer input counts must remain aligned with chip-specific capabilities.

## Test/Build Signals

Build validation should catch missing declarations, incompatible ALSA API changes, and macro misuse in chip drivers. Runtime signals include correct creation of generated mixer/MUX/DSP controls, successful DAI registration using `arizona_dai_ops`, stable jack notifier registration/unregistration, and correct exposure of FLL/sysclk controls through chip drivers that call the declared helpers.
