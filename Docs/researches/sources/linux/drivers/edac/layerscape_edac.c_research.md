# Research: sources/linux/drivers/edac/layerscape_edac.c

## Purpose
`layerscape_edac.c` is a thin EDAC wrapper for NXP/Freescale Layerscape memory controllers. It does not implement register decode itself; instead it selects the supported OF compatibles, normalizes EDAC operating mode, and registers the platform driver implemented in the shared Freescale DDR EDAC layer.

## Important APIs/data structures
- `fsl_ddr_mc_err_of_match[]`: device-tree compatible table for QorIQ and i.MX9 memory controllers, with `.data` used to distinguish `TYPE_IMX9`.
- `struct platform_driver fsl_ddr_mc_err_driver`: binds `.probe = fsl_mc_err_probe` and `.remove = fsl_mc_err_remove`, both provided by `fsl_ddr_edac.h`.
- `edac_op_state`: module parameter constrained here to polling or interrupt mode.

## Control flow
Module init first refuses to load if GHES devices already own firmware-first error handling. It then validates `edac_op_state`, accepting only `EDAC_OPSTATE_POLL` and `EDAC_OPSTATE_INT` and forcing interrupt mode as the default fallback. After that it registers the platform driver.

When the platform bus matches one of the compatible strings, control transfers to the shared Freescale probe function `fsl_mc_err_probe()`. This file itself performs no controller discovery, MMIO mapping, or error reporting logic beyond dispatching into that shared implementation. Module exit simply unregisters the platform driver.

## Dependencies
- `edac_module.h` for `edac_op_state` and GHES ownership checks.
- `fsl_ddr_edac.h`, which supplies the real probe/remove logic and shared Freescale DDR EDAC implementation.
- Device-tree matching on OF platforms.

## Integration points
- Platform-driver registration on top of the OF match table.
- GHES/firmware-first coordination through `ghes_get_devices()`.
- Passes controller-type metadata to the shared Freescale driver through the match-table `.data` field.

## Risks
- Because this file is only a wrapper, any misunderstanding of supported `edac_op_state` modes or OF match data directly affects the shared driver behavior.
- The default-to-interrupt fallback may hide misconfiguration by silently overriding invalid module parameters.
- Real functionality lives outside this file, so local changes can appear harmless while still breaking integration with `fsl_ddr_edac.h`.

## Test/build signals
- Build signals: requires the shared Freescale DDR EDAC code and OF platform-driver support.
- Probe-time signals: only explicit message here is `"MC fails to register"` if platform-driver registration fails.
- Runtime signals come from the shared `fsl_mc_err_probe()` implementation rather than this wrapper.
- Validation should focus on compatible matching, GHES exclusion, and correct selection between polling and interrupt operation.
