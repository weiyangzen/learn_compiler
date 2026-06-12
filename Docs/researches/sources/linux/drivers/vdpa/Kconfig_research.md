# Research: sources/linux/drivers/vdpa/Kconfig

## Purpose
This Kconfig file defines the vDPA driver menu and selectable vDPA backends. It gates the generic vDPA bus support and vendor-specific drivers for simulator, userspace, PCI, Mellanox, Alibaba ENI, SolidRun, AMD/Pensando, and Octeon EP devices.

## Important APIs/data structures
The important units are Kconfig symbols: `VDPA`, `VDPA_SIM`, `VDPA_SIM_NET`, `VDPA_SIM_BLOCK`, `VDPA_USER`, `IFCVF`, `MLX5_VDPA`, `MLX5_VDPA_NET`, `MLX5_VDPA_STEERING_DEBUG`, `VP_VDPA`, `ALIBABA_ENI_VDPA`, `SNET_VDPA`, `PDS_VDPA`, and `OCTEONEP_VDPA`. Dependencies and `select` clauses encode required kernel facilities such as `NET`, `PCI_MSI`, `MLX5_CORE`, `VHOST_RING`, `VHOST_IOTLB`, `VIRTIO_PCI_LIB`, and `VIRTIO_PCI_LIB_LEGACY`.

## Control flow
The top-level `menuconfig VDPA` must be enabled before child options become visible. Each child symbol then controls which directories or objects are built by the matching Makefiles. `MLX5_VDPA` is a hidden bool selected by `MLX5_VDPA_NET`; `MLX5_VDPA_STEERING_DEBUG` toggles optional debugfs counter code. `OCTEONEP_VDPA` depends on `m`, forcing module-only builds.

## Dependencies
The file depends on kernel configuration infrastructure and symbols declared elsewhere in networking, PCI, virtio, vhost, IOMMU, MLX5, and vendor core subsystems.

## Integration points
The symbols here map directly into `drivers/vdpa/Makefile` and subdirectory Makefiles. They also guard preprocessor conditionals such as `CONFIG_MLX5_VDPA_STEERING_DEBUG` in the mlx5 debug and steering code.

## Risks
Incorrect dependencies can permit impossible builds or hide valid configurations. The `SNET_VDPA` entry has an unusual leading-space `config` line, and `OCTEONEP_VDPA` being module-only means built-in test configurations cannot exercise it. Selecting support libraries rather than depending on them can pull extra subsystems into builds.

## Test/build signals
Build signals include `olddefconfig` or `menuconfig` visibility, successful allmodconfig coverage for module drivers, and expected object inclusion through generated `.config` symbols. Runtime testability depends on hardware or simulator availability for each selected backend.
