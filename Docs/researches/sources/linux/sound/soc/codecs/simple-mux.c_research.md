# Research: sources/linux/sound/soc/codecs/simple-mux.c

## Purpose
`simple-mux.c` implements a generic two-input, one-output ASoC audio mux controlled by a GPIO. It models selectable analog routing with optional custom labels and idle-state behavior.

## Important APIs/Data Structures
`struct simple_mux` stores the mux GPIO, current selection, two labels, idle state, copied `soc_enum`, copied mux control, copied DAPM widgets/routes, and a component driver. The driver copies static templates into per-device storage so labels and control route strings can be customized safely per instance. `simple_mux_control_get()`/`put()` expose the mux selection, and `simple_mux_event()` applies active or idle GPIO values on DAPM transitions.

## Control Flow
Platform probe allocates private state, obtains required `mux` GPIO, copies default templates, wires per-instance arrays into the component driver, optionally overrides `state-labels`, parses `idle-state`, rewrites enum/control/route pointers to use per-instance labels, and registers the component. Userspace mux changes update `priv->mux`; if the component is powered enough or idle state is `as-is`, the GPIO is updated immediately and DAPM power is recomputed. DAPM pre-power-up restores the selected GPIO value, while post-power-down applies configured idle state.

## Dependencies
The file depends on GPIO descriptors, OF properties, Linux mux idle-state constants, and ASoC DAPM/component APIs. It matches device tree compatible `simple-audio-mux`.

## Integration Points
Machine graphs route sources into `IN1` and `IN2`, select through DAPM mux `MUX`, and output through `OUT`. Device tree can provide a `mux` GPIO, optional two-string `state-labels`, and optional `idle-state`.

## Risks
`simple_mux_control_put()` checks `item > e->items`; because valid enum items are zero-based, `item == e->items` is not rejected there and relies on downstream behavior. The GPIO is required, so a missing descriptor fails probe. The driver supports only two states and one GPIO; more complex muxes need another implementation. Per-instance template copying must keep array sizes consistent with the static definitions.

## Test/Build Signals
Build validation requires ASoC, GPIO, OF, and mux header support. Runtime validation includes probe failure on missing mux GPIO, label override behavior, idle-state validation, GPIO changes from ALSA mux control, DAPM route switching, and idle GPIO application after power-down.

