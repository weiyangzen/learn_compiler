# Research: sources/linux/drivers/infiniband/ulp/srp/Kconfig

## Purpose

This Kconfig entry defines the build-time option for the InfiniBand SCSI RDMA Protocol initiator driver. It controls whether SRP support is disabled, built into the kernel, or built as a module.

## Important APIs/Data Structures

- `config INFINIBAND_SRP` introduces the configuration symbol consumed by `Kbuild`.
- The symbol is `tristate "InfiniBand SCSI RDMA Protocol"`.
- Dependencies are `SCSI && INFINIBAND_ADDR_TRANS`.
- It selects `SCSI_SRP_ATTRS`.
- Help text describes access to storage devices that speak SRP over InfiniBand and points to INCITS T10 for the protocol.

## Control Flow

- Kernel configuration tools show this option only when SCSI support and InfiniBand address translation are available.
- Selecting the option as built-in or module causes the Kbuild rule to include `ib_srp.o`.
- The `select SCSI_SRP_ATTRS` line ensures the shared SCSI SRP attributes support is enabled with the driver.

## Dependencies

- Depends on the kernel SCSI subsystem.
- Depends on InfiniBand address translation support.
- Selects SCSI SRP attribute support.
- Ties directly to `sources/linux/drivers/infiniband/ulp/srp/Kbuild`.

## Integration Points

- Provides the configuration knob for the SRP initiator in the InfiniBand ULP area.
- Enables the build rule that produces the SRP driver object.
- Integrates SRP transport support with SCSI attribute infrastructure.

## Risks

- `select` can force `SCSI_SRP_ATTRS` without exposing its own dependencies here; the selected symbol must remain safe under the stated dependencies.
- If dependencies are too narrow, users cannot enable SRP in valid configurations. If too broad, invalid builds can occur.
- This file does not document runtime module parameters or behavior; those live in implementation files outside the listed scope.

## Test/Build Signals

- Config signal: menuconfig presents `INFINIBAND_SRP` only when `SCSI` and `INFINIBAND_ADDR_TRANS` are enabled.
- Build signal: enabling the symbol activates `obj-$(CONFIG_INFINIBAND_SRP) += ib_srp.o`.
- Dependency signal: `SCSI_SRP_ATTRS` is selected automatically when SRP is enabled.
