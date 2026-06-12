# Research: sources/linux/drivers/infiniband/ulp/srpt/Kconfig

## Purpose
This Kconfig fragment declares the `INFINIBAND_SRPT` option for building the SCSI RDMA Protocol target driver.

## Important APIs/Data Structures
The single symbol is `config INFINIBAND_SRPT`, a tristate option named "InfiniBand SCSI RDMA Protocol target support". It depends on `INFINIBAND`, `INFINIBAND_ADDR_TRANS`, and `TARGET_CORE`.

## Control Flow
Kconfig evaluates this symbol during kernel configuration. If selected as built-in or module, the corresponding Makefile includes `ib_srpt.o`.

## Dependencies
The dependencies encode the implementation requirements visible in `ib_srpt.c`: RDMA verbs and CM infrastructure through InfiniBand support, address translation for RDMA/CM operation, and the LIO target core for SCSI target fabric integration.

## Integration Points
This symbol is consumed by `sources/linux/drivers/infiniband/ulp/srpt/Makefile`. It also controls whether users can enable SRPT support as part of the InfiniBand upper-layer protocol menu.

## Risks
Incorrect dependencies would allow build attempts without required RDMA address translation or target-core APIs. Because this option is tristate, module and built-in ordering must remain compatible with target-core registration in `ib_srpt.c`.

## Test/Build Signals
Configuration tests should verify that `INFINIBAND_SRPT=m` builds an `ib_srpt` module and that disabling any dependency hides or disables the option.
