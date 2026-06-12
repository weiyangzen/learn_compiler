# Research: sources/linux/sound/soc/fsl/imx-audmux.h

## Purpose
`imx-audmux.h` is the public header for i.MX AUDMUX users. It includes the DT binding bit definitions and declares the v1/v2 port-configuration functions exported by `imx-audmux.c`.

## Important APIs/Data Structures
- `imx_audmux_v1_configure_port(unsigned int port, unsigned int pcr)` writes an IMX21-style PCR value.
- `imx_audmux_v2_configure_port(unsigned int port, unsigned int ptcr, unsigned int pdcr)` writes IMX31-style PTCR/PDCR values.
- Included binding header provides macros such as `IMX_AUDMUX_V2_PTCR_*` and `IMX_AUDMUX_V2_PDCR_*`.

## Control Flow
This header contains only declarations. Control flow belongs to callers that assemble PCR/PTCR/PDCR values and to the AUDMUX driver that validates hardware type and writes registers.

## Dependencies
- Depends on `dt-bindings/sound/fsl-imx-audmux.h`.
- The declared functions are available only when the AUDMUX driver is built and initialized.

## Integration Points
- Used by i.MX machine drivers that need to program internal and external audio mux ports before registering an ASoC card.
- Provides a common API for board-specific routing without exposing AUDMUX register mapping details.

## Risks
- No stubs are provided for builds without the AUDMUX driver, so users must depend on the proper Kconfig selection.
- Callers must use zero-based port numbers even if hardware manuals describe one-based ports.

## Test/Build Signals
- Build signal is successful linking of machine drivers against the exported AUDMUX symbols.
- Runtime signal is successful nonzero route setup through `imx_audmux_v*_configure_port()` before audio stream startup.
