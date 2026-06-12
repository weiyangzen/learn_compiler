# Research: sources/linux/drivers/net/ethernet/qualcomm/ppe/ppe_debugfs.c

## Purpose
This file exposes PPE packet and drop counters through debugfs. It creates per-counter files, reads hardware counter tables using regmap, formats nonzero entries for users, and clears counters when the debugfs files are written.

## Important APIs/Data Structures
- `enum ppe_cnt_size_type` describes one-word, three-word, and five-word counter layouts.
- `enum ppe_cnt_type` identifies BM, parser, port RX/TX, VLAN RX/TX, L2 forwarding, CPU code, and QM counters.
- `struct ppe_debugfs_entry` stores file name, counter type, and owning `ppe_device`.
- `ppe_debugfs_setup()` and `ppe_debugfs_teardown()` are the public lifecycle APIs.
- `ppe_pkt_cnt_get()` decodes counters from one or more registers, including split drop-count fields.
- `ppe_packet_counter_show()` dispatches reads to counter-specific formatter functions.
- `ppe_packet_counter_write()` clears the register tables for the selected counter type.

## Control Flow
Setup creates a debugfs directory for the device and one file per entry in `debugfs_files`. Reading a file enters `single_open`, dispatches based on `counter_type`, loops over the relevant register table, and prints only nonzero counters. Writing a file ignores content and clears all counter registers associated with that counter type. Teardown removes the whole debugfs tree.

## Dependencies
The file depends on Linux debugfs, seq_file, bitfield, device logging, and regmap APIs. It includes `ppe.h`, `ppe_config.h`, `ppe_debugfs.h`, and `ppe_regs.h` for device state and register table definitions.

## Integration Points
`ppe.c` calls setup after successful hardware configuration and teardown on remove. Counter addresses and field definitions come from `ppe_regs.h`; counter enablement is configured by `ppe_config.c`.

## Risks
Writing any debugfs counter file clears hardware counters, which is useful for diagnostics but destructive for ongoing observation. The code assumes table sizes and counter word layouts match hardware. Regmap read failures abort the current debugfs read and log device errors. Since only nonzero values are printed, absence from output can mean zero, disabled counter, or failed configuration outside the shown path.

## Test/Build Signals
Build with `CONFIG_DEBUG_FS` support and `CONFIG_QCOM_PPE`. Runtime signals are debugfs files named `bm`, `parse`, `port_rx`, `vlan_rx`, `l2_forward`, `cpu_code`, `vlan_tx`, `port_tx`, and `qm`, readable formatted counters, and counters clearing after writing to a file.
