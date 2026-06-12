# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_debugfs.h

## Purpose
This header defines the debugfs container structures and lifecycle prototypes used by the HNS RoCE driver.

## Important APIs/Data Structures
- `struct hns_debugfs_seqfile` stores a seq_file read callback and private data pointer.
- `struct hns_sw_stat_debugfs` stores the software-statistics directory and seqfile descriptor.
- `struct hns_roce_dev_debugfs` groups per-device debugfs roots.
- Prototypes expose module and device debugfs init/register/unregister/cleanup functions.

## Control Flow
The header is declarative. `hns_roce_debugfs.c` fills the structures when registering a device and uses the stored callbacks when debugfs files are opened.

## Dependencies
The structures use `struct dentry` and `struct seq_file` types supplied by kernel debugfs/seq_file headers included by implementation files. It forward declares `struct hns_roce_dev` for lifecycle APIs.

## Integration Points
`struct hns_roce_dev` embeds `struct hns_roce_dev_debugfs`, so this header is included from `hns_roce_device.h`. Device init/exit code calls the declared functions to publish or remove diagnostics.

## Risks
Because this header is pulled into the central device header, changes can affect many HNS RoCE compilation units. Adding new debugfs groups requires coordinated initialization and recursive cleanup in the implementation.

## Test/Build Signals
Build coverage checks that embedded debugfs structures are visible to `hns_roce_device.h`. Runtime validation is through debugfs file presence and successful cleanup when devices are removed.
