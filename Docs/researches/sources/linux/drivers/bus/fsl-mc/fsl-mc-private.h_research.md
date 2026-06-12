# Research: sources/linux/drivers/bus/fsl-mc/fsl-mc-private.h

## Purpose
Defines the private contract for the `fsl-mc` bus implementation: MC command IDs, firmware command payload layouts, minimum supported versions, internal bus/resource/UAPI structures, and cross-file function declarations.

## Important APIs/data structures
- Command ID/version macros for MC management modules:
  - DPMNG, DPMCP, DPRC, DPBP, DPCON, and generic object commands.
- Firmware payload/response structs such as:
  - `struct dpmng_rsp_get_version`
  - `struct dprc_rsp_get_attributes`
  - `struct dprc_rsp_get_obj`
  - `struct dprc_region_desc`
  - `struct dprc_endpoint`
- Version gates:
  - `DPMCP_MIN_VER_MAJOR/MINOR`
  - `DPRC_MIN_VER_MAJOR/MINOR`
- `struct fsl_mc_resource_pool`: bookkeeping for allocatable resources per DPRC bus.
- `struct fsl_mc_uapi`: state for the userspace miscdevice endpoint.
- `struct fsl_mc_bus`: embeds `struct fsl_mc_device` and adds resource pools, IRQ resources, scan serialization, cached DPRC attributes, and UAPI state.
- Function declarations for command wrappers, bus/device helpers, resource allocation, UAPI creation, MSI setup, and MC portal handling.

## Control flow
- This header does not execute code, but it determines control flow in sibling files by:
  - encoding the exact command IDs used to build `mc_encode_cmd_header()` calls
  - defining the wire-format structs that `mc_send_command()` fills/parses
  - centralizing internal object ownership in `struct fsl_mc_bus`
  - hiding UAPI support behind `CONFIG_FSL_MC_UAPI_SUPPORT` stubs
- Version constants drive runtime compatibility checks, especially DPMCP portal allocation and DPRC API usage.

## Dependencies
- Public MC API types from `<linux/fsl/mc.h>`.
- Generic kernel subsystems used by internal structs: mutexes, ioctl, miscdevice, linked lists, IRQ domains, resources.
- Sibling source files that implement the declared helpers.

## Integration points
- Included by all listed `fsl-mc` implementation files, making it the central internal ABI for this driver family.
- Bridges Linux-visible structures (`fsl_mc_device`, `miscdevice`) with firmware-visible command layouts.
- UAPI and resource-allocation code depend on the exact embedded layout of `struct fsl_mc_bus`.

## Risks
- Because it defines on-wire payloads, layout mistakes or version skew here would corrupt all MC command traffic.
- The header mixes many module-specific command families, so maintenance errors can introduce subtle command-ID collisions or wrong version selection.
- `struct fsl_mc_bus` is shared across multiple C files; field-order or semantic changes can ripple widely.
- Conditional UAPI stubs mean call sites must tolerate a no-op implementation when the config option is disabled.

## Test/build signals
- Build-time signal is broad: all `fsl-mc` source files include this header, so declaration or layout regressions tend to fail compilation quickly.
- Runtime signals surface as MC command failures, version rejection, or incorrect device/resource behavior in sibling files.
- There are no direct tests here; validation is by successful command exchange and subsystem behavior across the `fsl-mc` stack.
