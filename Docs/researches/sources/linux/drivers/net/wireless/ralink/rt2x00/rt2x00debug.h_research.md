# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2x00debug.h

## Purpose
`rt2x00debug.h` defines the per-driver debugfs register-access contract used by `rt2x00debug.c`. It lets each hardware driver describe readable/writable register spaces without duplicating debugfs plumbing.

## Important APIs/Data Structures
`enum rt2x00debugfs_entry_flags` currently defines `RT2X00DEBUGFS_OFFSET`, which tells debugfs to pass byte offsets rather than word indices. `RT2X00DEBUGFS_REGISTER_ENTRY()` generates register entry structures with read/write callbacks, flags, word base, word size, and word count. `struct rt2x00debug` groups owner module and register entries for CSR, EEPROM, BBP, RF, and RFCSR.

## Control Flow
Hardware drivers populate `struct rt2x00debug`. Debugfs registration examines each entry; if a read callback exists, it creates `<space>_offset` and `<space>_value` files. Reads/writes use stored offset, base, size, and flags to compute callback arguments.

## Dependencies
The header forward-declares `struct rt2x00_dev` and depends on Linux `struct module` through users. It is included by `rt2x00.h` and consumed by debugfs implementation plus driver-specific debug descriptors.

## Integration Points
`struct rt2x00_ops.debugfs` points to a `struct rt2x00debug` when debugfs is enabled. RT2800 exposes `rt2800_rt2x00debug` through that field, allowing common debugfs code to read hardware-specific registers.

## Risks
Incorrect word base/size/count values can make debugfs access invalid registers. Missing owner setup can break module lifetime protection. Write callbacks expose direct register modification, so drivers must only publish safe enough spaces for debugging.

## Test/Build Signals
Build with debugfs enabled and drivers defining register entries. Runtime signals include correct creation of register debugfs files, offset bounds checking, and successful reads/writes through driver callbacks.
