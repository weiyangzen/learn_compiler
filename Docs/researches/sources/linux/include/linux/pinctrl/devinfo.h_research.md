# Research: sources/linux/include/linux/pinctrl/devinfo.h

## Purpose
`pinctrl/devinfo.h` defines per-device pinctrl bookkeeping used by the driver core to store a device's pinctrl handle and common pin states.

## Important APIs/Data Structures
- `struct dev_pin_info` stores a `struct pinctrl *` plus default and init states, and sleep/idle states when `CONFIG_PM` is enabled.
- `pinctrl_init_done()` signals that device pinctrl initialization is complete.
- `dev_pinctrl()` returns the device's pinctrl handle or `NULL`.

## Control Flow
During device initialization, the pinctrl core populates `dev->pins` with a `dev_pin_info` object and common states. Driver core or PM paths then use this state container to select appropriate pin states. `dev_pinctrl()` is a read helper for consumers that need the underlying handle.

## Dependencies
With `CONFIG_PINCTRL`, the header includes `linux/device.h` and `linux/pinctrl/consumer.h`. Disabled builds provide simple stubs returning success or `NULL`.

## Integration Points
It integrates pinctrl with the generic device model, especially automatic state selection during probe and power-management transitions.

## Risks
Callers must handle devices without `dev->pins`. The sleep/idle fields exist only under `CONFIG_PM`, so code must preserve configuration guards. Disabled stubs mean initialization can appear complete even when no pinctrl core is present.

## Test/Build Signals
Build coverage should include pinctrl and PM combinations. Runtime signals include device probe pin state setup, `dev_pinctrl()` returning expected handles, and PM state storage for sleep/idle transitions.
