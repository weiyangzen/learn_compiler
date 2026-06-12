# Research: sources/linux/sound/soc/fsl/imx-audmux.c

## Purpose
`imx-audmux.c` configures the i.MX AUDMUX crossbar used to connect SSI ports and external audio pins. It exposes v1 and v2 port-configuration helpers to machine drivers, applies optional DT defaults, preserves registers across suspend, and offers debugfs inspection for v2 hardware.

## Important APIs/Data Structures
- Exported APIs: `imx_audmux_v1_configure_port()` and `imx_audmux_v2_configure_port()`.
- Global state includes `audmux_clk`, `audmux_base`, `regcache`, `reg_max`, and `audmux_type`.
- `imx_audmux_parse_dt_defaults()` reads child `fsl,audmux-port` and `fsl,port-config` properties.
- Debugfs helpers expose per-port PTCR/PDCR decoding for IMX31-style AUDMUX.

## Control Flow
Probe maps registers, obtains the optional clock, identifies v1/v2 hardware from OF match data, initializes debugfs and a suspend cache, then applies child-node default port configuration. v1 configuration writes a single PCR register through the static `port_mapping`; v2 configuration enables the clock, writes PTCR and PDCR, then disables the clock. Suspend caches all registers, and resume restores them.

## Dependencies
- Depends on OF compatible strings `"fsl,imx21-audmux"` and `"fsl,imx31-audmux"`.
- Uses register bit definitions from `dt-bindings/sound/fsl-imx-audmux.h` via `imx-audmux.h`.
- Uses optional `CONFIG_DEBUG_FS` for human-readable port state.

## Integration Points
- Machine drivers such as `imx-es8328.c` and `imx-sgtl5000.c` call the exported configure functions before card registration.
- Device-tree default configuration allows board files to describe AUDMUX routing without machine-driver calls.
- Registered at `subsys_initcall`, making the AUDMUX service available early to audio machine drivers.

## Risks
- Global singleton state assumes one active AUDMUX instance.
- `clk_prepare_enable(audmux_clk)` is called even when clock acquisition failed and `audmux_clk` was set to NULL; this depends on clock helper tolerance.
- DT default parsing continues after malformed children, which may leave partially configured routing.
- Direct exported writes have no locking around concurrent callers.

## Test/Build Signals
- Build requires OF, platform driver support, and AUDMUX DT binding definitions.
- Runtime signals include successful probe, valid debugfs `audmux/ssi*` entries on v2, and working audio routes configured by machine drivers.
- Suspend/resume testing should confirm PTCR/PDCR or PCR registers are restored.
