# Research: sources/linux/drivers/base/pinctrl.c

## Purpose
This file is the driver-core bridge to the pinctrl consumer API. It acquires a device’s pinctrl handle before probe, selects an initial/default state, and caches optional sleep/idle states for later PM use.

## Important APIs/Data Structures
- `pinctrl_bind_pins(struct device *dev)`: the single exported entry point.
- Uses `dev->pins` as a per-device container holding:
  `pinctrl` handle, `default_state`, `init_state`, and optionally `sleep_state` and `idle_state`.
- Pinctrl consumer APIs:
  `devm_pinctrl_get()`, `pinctrl_lookup_state()`, `pinctrl_select_state()`, `devm_pinctrl_put()`.

## Control Flow
- The function first skips devices whose OF node was marked reused, avoiding duplicate pinctrl setup.
- It allocates `dev->pins` with devres semantics.
- It acquires the pinctrl handle; missing handles are treated as mostly non-fatal except for probe deferral or `-EINVAL`.
- It looks up the `default` state; without that state the helper falls back to cleanup and generally returns success.
- It then looks up the optional `init` state:
  if present, selects it; otherwise selects the `default` state.
- Under `CONFIG_PM`, it additionally looks up but does not select the optional `sleep` and `idle` states for later power-management code.
- Cleanup frees both the pinctrl handle and the allocated pin container; only `-EPROBE_DEFER` and `-EINVAL` are propagated as hard errors.

## Dependencies
- Driver core `struct device`.
- Pinctrl consumer and per-device metadata headers.
- Devres allocation helpers from the core memory-management layer.
- Optional PM-specific state caching depends on `CONFIG_PM`.

## Integration Points
- Called by the device core before driver probe, so drivers inherit a consistent pre-probe pinmux policy.
- Populates `dev->pins`, which later PM or subsystem code can use to switch to cached sleep/idle states.
- Respects `of_node_reused`, which matters for devices sharing firmware nodes across logical instances.

## Risks
- The helper deliberately ignores many missing-state errors, which is convenient for optional pinctrl but can hide incomplete firmware descriptions.
- `-EINVAL` is treated as serious and propagated; that makes malformed pinctrl configurations fail probe early.
- Because setup happens before probe, incorrect init/default state selection can affect driver probe behavior directly.

## Test/Build Signals
- Primary validation is behavioral during probe:
  verify that devices with `default` plus optional `init` states enter the expected mux state before driver callbacks run.
- Error-path coverage should include:
  no pinctrl provider, no `default` state, `init` present, `init` absent, and `-EPROBE_DEFER`.
- PM-enabled builds should confirm that `sleep` and `idle` states are cached when present.
