# Research: sources/linux/drivers/cdx/controller/Kconfig

## Purpose
This Kconfig file defines the `CDX_CONTROLLER` option for the AMD/Xilinx CDX controller transport implementation. It sits under the `CDX_BUS` menu gate and describes the firmware-facing controller driver.

## Important APIs/data structures
- `config CDX_CONTROLLER`: tristate symbol for the transport/controller driver.
- `select REMOTEPROC` and `select RPMSG`: build-time requirements reflecting the controller’s dependence on a remote processor and RPMsg transport.

## Control flow
- Kconfig only exposes this option if `CDX_BUS` is enabled because the file is wrapped in `if CDX_BUS`.
- If selected, the local Makefile will build `cdx-controller.o`, which aggregates the controller transport sources.

## Dependencies
- Requires `HAS_DMA`.
- Implicitly depends on the parent `CDX_BUS` option and the RPMsg/remoteproc subsystems selected by this entry.

## Integration points
- Connects the CDX bus core to the Versal-net controller implementation.
- Encodes that controller bring-up is transport-driven rather than a purely local MMIO driver.

## Risks
- The `select` lines force in RPMsg and remoteproc support, so configuration mistakes can broaden subsystem enablement on target builds.
- Because the option is tristate while `CDX_BUS` is bool, modular controller builds still rely on a built-in bus core arrangement.

## Test/build signals
- Successful selection should build the controller subtree from `drivers/cdx/controller/Makefile`.
- Compile success across remoteproc/RPMsg APIs is the immediate build signal.
