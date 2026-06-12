# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/rm.c

## Purpose
Assembles the r535 RM implementation descriptor and API table for Nouveau GSP-RM support.

## Important APIs/data structures
Defines `r535_wpr_libos2`, `r535_wpr_libos3`, `r535_api`, and public implementations `r535_rm_tu102` and `r535_rm_ga102`. The API table wires GSP, RPC, control, allocation, client/device, FBSR, display, FIFO, CE, GR, NVDEC, NVENC, NVJPG, and OFA adapters.

## Control flow
No functions execute here. Device-selection code elsewhere chooses one of the exported `nvkm_rm_impl` instances, then uses its WPR sizing policy and API table throughout boot/runtime.

## Dependencies
Depends on `<rm/rm.h>` and `nvrm/gsp.h` for WPR heap constants. It also depends on all referenced `r535_*` API symbols being linked.

## Integration points
This is the central integration table for the listed r535 files. `r535_rm_tu102` uses LibOS2 WPR sizing; `r535_rm_ga102` uses LibOS3 sizing.

## Risks
Missing or wrong function-table entries disable entire engine families or point devices at incompatible ABI handlers. WPR heap constants must match firmware generation and GPU family.

## Test/build signals
Build signal is successful resolution of all `r535_*` symbols. Runtime signal is selected RM implementation booting firmware and exposing all expected API submodules.
