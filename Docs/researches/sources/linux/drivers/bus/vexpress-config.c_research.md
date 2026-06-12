# Research: sources/linux/drivers/bus/vexpress-config.c

## Purpose
This file implements the Versatile Express configuration bus bridge. It exposes board control/system-configuration transactions as regmaps, serializes access to the shared SYS_CFG registers, and populates DT children that consume those configuration services.

## Important APIs/Data Structures
- `struct vexpress_syscfg`: device-local state with MMIO base and a list of active function regmaps.
- `struct vexpress_syscfg_func`: per-consumer regmap context storing prebuilt command templates derived from DT topology and function descriptors.
- `struct vexpress_config_bridge` and `vexpress_config_bridge_ops`: parent-to-child bridge abstraction used by `devm_regmap_init_vexpress_config()`.
- Core execution path: `vexpress_syscfg_exec()` issues one SYS_CFG transaction and waits for completion.
- Exported API: `devm_regmap_init_vexpress_config()` for child devices.

## Control Flow
- Probe maps the SYSREG block, determines the master site from hardware, stores a bridge object in driver data, optionally validates DT HBI against hardware IDs, and populates `arm,vexpress,config-bus` children that reference this bridge.
- A child calls `devm_regmap_init_vexpress_config()`, which delegates to `vexpress_syscfg_regmap_init()`.
- Regmap init reads topology properties (`site`, `position`, `dcc`) from the DT ancestry, parses `arm,vexpress-sysreg,func`, builds one or more command templates, and creates a custom regmap whose read/write operations call `vexpress_syscfg_exec()`.
- `vexpress_syscfg_exec()` writes data/control registers, then polls `SYS_CFGSTAT`, sleeping when possible, until completion, error, signal interruption, or timeout.
- Regmap teardown removes the function object from the bridge list and releases the regmap.

## Dependencies
- Regmap, OF, platform-device, devres, and scheduler APIs.
- Hardware register protocol defined by the VExpress SYS_CFGDATA/SYS_CFGCTRL/SYS_CFGSTAT block.
- Child device integration depends on phandles via `arm,vexpress,config-bridge`.

## Integration Points
- Child drivers do not touch SYS_CFG registers directly; they obtain a regmap from the exported helper and access configuration functions as indexed registers.
- DT properties on parent and ancestor nodes encode topology and function IDs, so correct DT modeling is mandatory.
- Global mutex `vexpress_config_mutex` serializes all config-bus transactions across consumers.

## Risks
- The bridge is shared state: a wedged or long-running transaction blocks all config-bus clients.
- Timeout/error handling is protocol-driven and not retried beyond the polling loop.
- The legacy energy-sensor quirk in `vexpress_syscfg_regmap_init()` means DT interpretation depends on compatible-specific historical behavior.
- `vexpress_syscfg_regmap_exit()` removes from the function list with a fragile list-manipulation path, so this area is easy to regress.

## Test/Build Signals
- Build signal: platform driver `vexpress-syscfg` and exported GPL symbol for the regmap helper.
- Probe signal: config-bus child nodes should populate when their bridge phandle matches the probed parent.
- Runtime signal: child regmap reads/writes must complete without `SYS_CFGSTAT_ERR`, `-ETIMEDOUT`, or `-EINTR`.
- Warning signal: DT HBI mismatch generates a `dev_warn()` indicating platform-description drift.
