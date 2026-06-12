# Research: sources/linux/drivers/infiniband/ulp/srp/Kbuild

## Purpose

This Kbuild fragment selects the SRP initiator object for compilation when the InfiniBand SCSI RDMA Protocol driver is enabled.

## Important APIs/Data Structures

- The only build rule is `obj-$(CONFIG_INFINIBAND_SRP) += ib_srp.o`.
- `CONFIG_INFINIBAND_SRP` is defined in the adjacent `Kconfig`.

## Control Flow

- During kernel build, Kbuild expands `obj-y` or `obj-m` depending on the value of `CONFIG_INFINIBAND_SRP`.
- If the option is disabled, `ib_srp.o` is not built from this directory rule.
- If the option is built-in or modular, `ib_srp.o` is included accordingly.

## Dependencies

- Depends on the kernel Kbuild system and the configuration symbol from `sources/linux/drivers/infiniband/ulp/srp/Kconfig`.
- Depends on the presence of `ib_srp.c` and any objects it requires, although those implementation files are outside this work item's research scope.

## Integration Points

- Connects the SRP Kconfig option to the actual object build.
- Participates in the InfiniBand ULP build hierarchy through parent make/Kbuild files outside the listed source set.

## Risks

- Any mismatch between the config symbol and the object rule would silently prevent the driver from building when enabled.
- This file builds only `ib_srp.o`; adding split objects would require updating this rule.

## Test/Build Signals

- Build signal: with `CONFIG_INFINIBAND_SRP=m`, the build emits `ib_srp.ko`; with `=y`, the object is linked built-in; with unset, it is omitted.
- Configuration signal: `Kconfig` dependencies must be satisfiable before this rule activates.
