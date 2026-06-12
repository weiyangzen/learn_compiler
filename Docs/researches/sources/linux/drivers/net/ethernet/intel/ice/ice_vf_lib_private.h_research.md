# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_vf_lib_private.h

## Purpose
`ice_vf_lib_private.h` exposes VF helper functions that are needed only by SR-IOV virtualization implementation files, while keeping them out of the driver-wide public VF interface. It documents that including it from files compiled without `CONFIG_PCI_IOV` is an error-prone layering violation.

## Important APIs/Data Structures
The header declares setup/teardown helpers (`ice_initialize_vf_entry`, `ice_deinitialize_vf_entry`, `ice_vf_vsi_release`, `ice_vf_ctrl_vsi_setup`, `ice_vf_ctrl_vsi_release`), reset/queue helpers (`ice_dis_vf_qs`, `ice_check_vf_init`), status and state helpers (`ice_err_to_virt_err`, `ice_is_vf_trusted`, `ice_vf_has_no_qs_ena`, `ice_is_vf_link_up`), and host-policy helpers (`ice_vsi_apply_spoofchk`, `ice_vf_init_host_cfg`). It forward-uses `struct ice_vf`, `struct ice_vsi`, and `struct ice_port_info` through `ice_vf_lib.h`.

## Control Flow
The file has no runtime control flow. Its build-time control flow is important: it includes `ice_vf_lib.h`, then emits a preprocessor warning if `CONFIG_PCI_IOV` is not set. Virtualization `.c` files include it to call helpers implemented in `ice_vf_lib.c` that should not be part of the general public API.

## Dependencies
It depends directly on `ice_vf_lib.h`, which supplies the VF data structure and shared public declarations. The comments tie the header to source files that are part of the Makefile's `ice-$(CONFIG_PCI_IOV)` set.

## Integration Points
`virt/queues.c` uses this header for queue-disable, link, and validation helpers. `virt/fdir.c` uses it for VF control VSI setup and VF/VSI access. Other SR-IOV files can use it for VF initialization, error mapping, and host configuration without exposing those symbols to the entire driver.

## Risks
The risk is architectural rather than algorithmic: adding broadly used APIs here can make non-SR-IOV files depend on a private SR-IOV-only layer. Conversely, moving a function from the public header to this header can break non-PCI-IOV builds if callers still compile without SR-IOV.

## Test/Build Signals
Build with `CONFIG_PCI_IOV=y` should compile all users cleanly. Build with `CONFIG_PCI_IOV=n` should not include this header from active compilation units; the warning is a useful signal of layering drift.
