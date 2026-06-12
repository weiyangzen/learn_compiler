# Research: sources/linux/drivers/pinctrl/sophgo/pinctrl-sophgo-common.c

## Purpose

This file implements the SoC-neutral Sophgo pinctrl framework used by the listed Sophgo data and ops files. It provides pin lookup, DT-to-map conversion, generic mux application, generic pinconf set/group-set dispatch, electrical value conversion helpers, and the common platform probe.

## Important APIs/Data Structures

`sophgo_get_pin` bsearches `pctrl->data->pindata` using `pinsize` and embedded `struct sophgo_pin.id`. `sophgo_pctrl_dt_node_to_map` converts DT child nodes into mux and optional group config maps and adds generic groups/functions. `sophgo_pmx_set_mux`, `sophgo_pconf_set`, and `sophgo_pconf_group_set` delegate to SoC-specific `sophgo_cfg_ops`. Electrical helpers convert pull, output-current, and Schmitt values using `sophgo_vddio_cfg_ops`. `sophgo_pinctrl_probe` registers and enables a pinctrl device from `struct sophgo_pinctrl_data`.

## Control Flow

Probe obtains match data, allocates `struct sophgo_pinctrl`, initializes locks, calls the SoC-specific `pctrl_init`, registers the pinctrl descriptor, and enables it. DT parsing counts child groups, allocates maps, reads each child's `pinmux` cells, resolves pin metadata, calls optional SoC validation and post-processing, adds each group, parses generic pinconf properties, and finally adds one function named after the parent node. Mux and config application later retrieve the group data and call SoC-specific register writers under raw spinlocks.

## Dependencies

The file depends on Linux bsearch, OF, pinctrl utility helpers, generic pinconf parsing, pinmux/pinctrl internals, and `pinctrl-sophgo.h`. SoC-specific correctness depends on callback tables supplied by CV18xx or SG2042-style implementations.

## Integration Points

All listed Sophgo SoC drivers integrate through `sophgo_pinctrl_probe` and `struct sophgo_pinctrl_data`. DT integration is through child `pinmux` arrays and generic pinconf properties. The common layer exposes no direct module driver; it exports `sophgo_pinctrl_probe`.

## Risks

Pin lookup requires sorted `pindata` arrays; this is not checked. Error cleanup in DT parsing frees maps but uses devm allocations for names/pins/group data, so partial registration behavior should be considered. `sophgo_pconf_group_set` computes one config value from the first pin and applies it to all pins, relying on SoC validation to prevent incompatible groups. Per-pin `sophgo_pin_set_config` return values are ignored in group set.

## Test/Build Signals

Build signals include exported symbol resolution for all Sophgo platform drivers. Runtime coverage should include missing match data, zero-pin data, invalid pins, invalid groups, DT config parsing, group config application, and successful pinctrl registration/enabling.
