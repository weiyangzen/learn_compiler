# Research: sources/linux/drivers/mtd/nand/raw/nandsim.c

## Purpose

`nandsim.c` implements the in-kernel NAND flash simulator. It exposes a configurable raw NAND chip to the MTD stack, emulates command/address/data cycles through a state machine, stores simulated pages in memory or an optional cache file, supports partitioning and bad-block-table modes, and injects bad blocks, weak erase blocks, weak pages, grave pages, and random bitflips for testing.

## Important APIs/Data Structures

- Module parameters configure ID bytes, bus width, timing delays, partitions, bad/weak/grave pages, bitflips, override size, cache file, BBT mode, and BCH strength.
- `struct nandsim` holds the embedded `nand_chip`, `nand_controller`, partitions, state machine registers, geometry, simulated storage, cache-file state, and debugfs entry.
- `ops[]` defines supported NAND operation state chains and required page-size options.
- `struct weak_block`, `struct weak_page`, and `struct grave_page` store fault-injection rules.
- `ns_controller_ops` provides `.attach_chip = ns_attach_chip` and `.exec_op = ns_exec_op`.
- Module lifecycle functions are `ns_init_module()` and `ns_cleanup_module()`.

## Control Flow

Module initialization validates parameters, allocates `struct nandsim`, seeds minimal geometry so READID works during `nand_scan()`, parses fault-injection lists, initializes the NAND controller, scans the simulated chip, optionally overrides size, initializes wear reporting and simulator geometry, creates the bad-block table, marks requested bad blocks, registers MTD partitions, and creates debugfs output.

Operation emulation is driven by `ns_exec_op()`, which converts generic NAND instructions into legacy-like CLE/ALE/data cycles. `ns_nand_write_byte()` accepts commands, address bytes, or data bytes based on simulated line state; `ns_find_operation()` identifies the matching operation chain; `ns_switch_state()` advances through the chain; and `ns_do_state_action()` performs reads, programs, erases, or offset changes. Reads fill an internal buffer from memory/file storage, optionally inject read failures or bitflips, and data-out instructions drain that buffer. Programs allocate pages lazily or update the cache file using NAND-style bitwise AND programming semantics.

Cleanup unregisters MTD, frees debugfs, simulated storage, wear arrays, BCH state through NAND cleanup, and all parsed fault-injection lists.

## Dependencies

The simulator depends on raw NAND and MTD core APIs, partition registration, debugfs/seq_file, vmalloc/slab allocation, random helpers, kernel file I/O for cache-file backing, page-cache helpers, delays, and optional software BCH support. It uses `nand_scan()`, `nand_create_bbt()`, `mtd_device_register()`, `mtd_block_markbad()`, `nand_cleanup()`, and raw NAND controller `exec_op` integration.

## Integration Points

To the MTD stack, nandsim behaves like a raw NAND controller and chip registered by a module. Test tools can select chip identity and behavior through module parameters, then exercise MTD, UBI, filesystem, BBT, ECC, and bad-block paths without hardware. Debugfs exposes wear statistics. The `exec_op` implementation allows the generic raw NAND core to drive the simulator through the same operation abstraction used by hardware controllers.

## Risks

The simulator intentionally approximates hardware and even rejects cached sequential read operations in `check_only` because its address-cycle model cannot distinguish them. Cache-file I/O must avoid reclaim recursion, so page acquisition and `memalloc_noreclaim` handling are delicate. Fault-injection parameters are parsed manually and can reject module load on malformed strings. The state machine is command-order-sensitive; unsupported or unexpected sequences switch to failed ready state, which may differ from real devices. The checkout contains duplicated-looking source fragments around some functions, so compile validation is important.

## Test/Build Signals

Build signals include successful module compilation with or without `CONFIG_MTD_NAND_ECC_SW_BCH`. Runtime signals include successful `modprobe nandsim` with selected ID bytes, visible MTD partitions, debugfs wear output, correct bad-block marking from `badblocks`, expected failures after weak-block or weak-page limits, random bitflip accounting in ECC statistics, and clean unload without leaked simulated pages or list entries.
