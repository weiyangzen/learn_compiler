# Research: sources/linux/fs/smb/smbdirect/Kconfig

## Purpose
Defines the build configuration symbol for the shared SMB Direct support library used by SMB over RDMA.

## Important APIs/Data Structures
Declares `config SMBDIRECT` with default tristate disabled. It depends on `INFINIBAND` and `INFINIBAND_ADDR_TRANS`, requires either module build or built-in InfiniBand, and selects `SG_POOL`.

## Control Flow
Kconfig dependency resolution determines whether the smbdirect object library can be built. There is no runtime control flow in this file.

## Dependencies
Depends on kernel RDMA/InfiniBand infrastructure and scatter-gather pool support. The `depends on m || INFINIBAND=y` constraint prevents invalid built-in/module combinations.

## Integration Points
The server RDMA transport includes `linux/smbdirect.h` and imports the SMBDIRECT namespace. Enabling this symbol makes the common smbdirect objects from the Makefile available to SMB server/client code that selects or depends on it.

## Risks
Incorrect dependency constraints can produce link failures or expose SMB Direct without required RDMA address translation support. Because it defaults off, consumers must explicitly select or enable it through higher-level SMB configuration.

## Test/Build Signals
Build matrix should cover disabled, module, and built-in RDMA configurations. Expected signals are successful dependency resolution, `smbdirect.o` compilation when enabled, and no unresolved SMBDIRECT symbols in KSMBD RDMA builds.
