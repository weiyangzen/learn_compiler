# Research: sources/linux/sound/soc/codecs/madera.h

## Purpose
`madera.h` is the shared internal/public contract for Madera-family ALSA SoC codec drivers. It defines common clock and FLL IDs, mixer/rate constants, shared private data structures, DAPM/control construction macros, exported controls/enums/TLVs, and function prototypes implemented by `madera.c`.

## Important APIs/Data Structures
The key state structures are `struct madera_priv`, which stores the Madera MFD pointer, ADSP cores, clock selections, DAI private state, input/output pending counters, DSP rate cache, rate-domain lock, TDM settings, and per-domain reference counts; `struct madera_dai_priv`, which stores each DAI clock source and PCM rate constraint; `struct madera_fll_cfg`, which carries calculated FLL N/theta/lambda/refdiv/fratio/gain fields; `struct madera_fll`, which stores FLL identity, base register, output frequency, and reference/sync sources; and `struct madera_enum`, which pairs an ASoC enum with a fixed value.

The header declares exported `madera_dai_ops`, `madera_simple_dai_ops`, `madera_inmux`, `madera_inmode`, shared rate/sample-rate/DFC/ISRC/ASRC/ANC/OSR enums, shared TLV arrays, mixer text/value tables, DSP rate controls, and mux controls. Macros such as `MADERA_MUX_ENUMS`, `MADERA_MIXER_ENUMS`, `MADERA_DSP_WIDGETS`, `MADERA_MIXER_ROUTES`, `MADERA_DSP_ROUTES`, `MADERA_RATE_ENUM`, `MADERA_EQ_CONTROL`, and `MADERA_LHPF_CONTROL` let chip-specific drivers declare consistent controls, widgets, and routes without duplicating boilerplate.

## Control Flow
The header itself has no runtime control flow, but it defines how Madera codec drivers are wired. Chip drivers allocate and populate `struct madera_priv`, initialize DAIs with `madera_init_dai()`, register controls and widgets built with the macros, and call `madera_core_init()` during component setup. ASoC then calls the exported DAI ops and DAPM event handlers declared here. FLL consumers initialize `struct madera_fll` with `madera_init_fll()` and later call one of the refclk/syncclk setters to apply or disable clocking.

Machine-driver interaction is represented by the inline notifier helpers. `madera_register_notifier()` and `madera_unregister_notifier()` recover the Madera MFD object from the component driver data and register callbacks on the parent MFD notifier chain.

## Dependencies
The header depends on Linux completion types, ALSA SoC definitions, Madera platform data, and the local `wm_adsp.h` interface. It also relies on constants from Madera platform headers, such as maximum AIF/input/output counts, and on register/bit definitions visible to source files that include both `madera.h` and the Madera MFD register headers.

## Integration Points
This file is included by `madera.c` and by chip-specific codec drivers for CS47Lxx/WM1840-class devices. It is the integration boundary for shared DAPM events, FLL setup, clock setup, input/output initialization, bus-error IRQ registration, output-mode switching, EQ/LHPF byte controls, and notifier registration. The macros directly shape the names and topology of ALSA controls, DAPM widgets, and DAPM routes exposed by each codec implementation.

## Risks
The macro layer hides large route/control expansions, so a chip driver can accidentally create inconsistent topology if the supplied base registers or names do not match hardware. Array dimensions in `struct madera_priv` are tied to `MADERA_MAX_DAI`, `MADERA_MAX_ADSP`, and domain group constants; callers must pass valid 0-based or 1-based indices according to each function's contract. The inline notifier helpers assume `snd_soc_component_get_drvdata()` returns a fully initialized `struct madera_priv`. FLL and clock ID constants overlap in some intentional cases, such as `MADERA_CLK_SRC_FLLAO_HI` and `MADERA_CLK_SRC_FLL1_DIV6`, so callers must use the right constant family for the target chip.

## Test/Build Signals
Build signals include successful compilation of all chip-specific Madera codec drivers against the declared exports and no macro expansion errors in DAPM/control definitions. Runtime signals include DAIs using the exported ops, controls appearing with expected names, notifier registration succeeding for machine drivers, FLL calls programming the expected hardware block, and route/control macros matching valid mixer source IDs up to `MADERA_NUM_MIXER_INPUTS`.
