# Research: sources/linux/drivers/usb/typec/mux/nb7vpq904m.c

## Purpose
`nb7vpq904m.c` drives the OnSemi NB7VPQ904M Type-C redriver. It programs channel equalization/gain/compression and routing for USB and DisplayPort modes, exposes a Type-C orientation switch and retimer, and forwards state to downstream switch/mux devices.

## Important APIs/Data Structures
- `struct nb7vpq904m` stores I2C/regmap state, enable GPIO, `vcc` regulator, local Type-C switch and retimer, downstream Type-C switch/mux handles, mutex, orientation, mode, SVID, and lane-swap flag.
- `nb7vpq904m_set_channel()` programs per-channel EQ, output compression, flat gain, and loss match values.
- `nb7vpq904m_set()` maps safe, USB, DP 4-lane, and DP+USB states into `GEN_DEV_SET_REG`, AUX/CC, and channel tuning registers.
- `nb7vpq904m_parse_data_lanes_mapping()` accepts normal or fully inverted four-lane endpoint mappings.

## Control Flow
- Probe initializes regmap/state, acquires enable GPIO and optional regulator, gets downstream Type-C switch/mux handles from fwnode, parses lane mapping, powers/enables the chip, registers a DRM AUX bridge, registers a local Type-C switch, and registers a Type-C retimer.
- Switch callback first forwards orientation to downstream switch, then updates local orientation and reprograms registers.
- Retimer callback updates local mode/SVID, reprograms registers, then forwards the equivalent mux state to downstream mux.
- Remove unregisters retimer/switch, disables GPIO/regulator, and puts downstream handles.

## Dependencies
- Depends on I2C, regmap, GPIO, regulator, OF graph, DRM AUX bridge, Type-C mux/switch APIs, Type-C retimer APIs, and DP constants.
- Matches `"onnn,nb7vpq904m"`.

## Integration Points
- Sits in a Type-C routing chain: it consumes upstream state as a switch/retimer and forwards orientation/mode to separate downstream Type-C switch/mux devices.
- Registers a DRM AUX bridge for DisplayPort AUX integration.

## Risks
- `devm_regulator_get_optional()` errors are returned directly; absent optional supply handling depends on regulator API behavior.
- Lane mapping supports only `{0,1,2,3}` and `{3,2,1,0}`.
- The driver must keep local redriver programming and downstream mux programming synchronized; failures after local writes can leave partial state.
- It only supports DP altmode for modal states.

## Test/Build Signals
- Kconfig symbol is `TYPEC_MUX_NB7VPQ904M`; build requires I2C and `REGMAP_I2C`, with optional DRM AUX bridge selection.
- Runtime signals include downstream switch/mux acquisition, enable GPIO assertion, regulator enable, DRM AUX bridge registration, and correct register updates for USB, DP C/E, and DP D/F modes.
