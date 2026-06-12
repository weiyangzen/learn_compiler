# Research: sources/linux/drivers/fpga/dfl.c

## Purpose
This is the core implementation of Intel FPGA Device Feature List support. It registers the DFL bus, parses DFL MMIO lists into FME and Port feature devices, creates optional char devices, maps feature resources and IRQs, supports private-feature DFL drivers, and provides SR-IOV port release/assignment helpers.

## Important APIs/Data Structures
Key internal structures are `struct dfl_dev_info`, `struct dfl_chardev_info`, `struct build_feature_devs_info`, and `struct dfl_feature_info`. Public exports include DFL enum-info allocation/add/free APIs, `dfl_fpga_feature_devs_enumerate()`, `dfl_fpga_feature_devs_remove()`, `dfh_find_param()`, `dfl_fpga_set_irq_triggers()`, feature-device init/uinit helpers, and port PF/VF configuration helpers.

## Control Flow
Initialization registers the `dfl` bus, initializes ID allocators, and allocates char-device ranges. PCI or other parent drivers populate `struct dfl_fpga_enum_info`; `dfl_fpga_feature_devs_enumerate()` registers a base FPGA region and parses each DFL range. `parse_feature_list()` walks DFH headers, `parse_feature_fiu()` starts a new FME or Port device, private/AFU entries become subfeatures, and `build_info_commit_dev()` registers a platform device with resources and feature metadata.

## Dependencies
The file depends on DFL register definitions from `dfl.h`, public DFL device types from `linux/dfl.h`, the FPGA region framework, platform devices, IDR/IDA, eventfd, user-copy helpers, MMIO accessors, and MSI-X/IRQ numbers supplied by parent enumeration.

## Integration Points
DFL platform devices named `dfl-fme` and `dfl-port` are consumed by feature-device drivers. Private DFL devices are also represented on the DFL bus through `struct dfl_device`, allowing drivers such as `dfl-n3000-nios.c` to bind by type and feature id. The SR-IOV helpers are called by `dfl-pci.c`.

## Risks
DFHv1 parsing trusts hardware-provided CSR offsets/sizes after bounds checks; malformed DFLs can stop enumeration. Feature IRQ parsing differs between DFHv0 feature-specific registers and DFHv1 parameter blocks, creating compatibility risk. Port release uses exclusive-open accounting and must not race with active users. Eventfd IRQ binding must roll back partially installed triggers on failure.

## Test/Build Signals
Build signals are successful DFL bus registration and char-device range allocation. Runtime signals include enumerated `dfl-fme` and `dfl-port` platform devices, DFL private devices on the bus, sysfs `type` and `feature_id` attributes, valid IRQ eventfd ioctls, and SR-IOV port release/assign paths.
