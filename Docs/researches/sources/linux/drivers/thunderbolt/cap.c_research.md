# Research: sources/linux/drivers/thunderbolt/cap.c

## Purpose
This file implements Thunderbolt/USB4 capability-list walking for ports and switches, including legacy TMU access handling and vendor-specific capability lookup.

## Important APIs/Data Structures
Public APIs are `tb_port_next_cap()`, `tb_port_find_cap()`, `tb_switch_next_cap()`, `tb_switch_find_cap()`, and `tb_switch_find_vse_cap()`. It reads `struct tb_cap_any` headers from port or switch config spaces and uses capability enums from `tb.h`.

## Control Flow
Port capability search optionally enables TMU access for Light Ridge or Eagle Ridge, walks `next` pointers starting from `first_cap_offset`, reads each header, compares the capability id, performs a Light Ridge dummy read, and disables TMU. Switch walking reads two dwords for the header, handles TMU and VSE header formats differently, treats out-of-range VSE offsets as end-of-list, and returns `-ENOENT` when not found.

## Dependencies
It depends on config-space accessors `tb_port_read()`, `tb_sw_read()`, `tb_sw_write()`, switch generation helpers, and definitions in `tb.h`.

## Integration Points
Other Thunderbolt components use these helpers to discover PHY, TMU, low-power, USB4, and vendor-specific capabilities before programming router or port features.

## Risks
Capability lists are hardware-provided; corrupt `next` pointers can cause invalid reads or early termination. Unknown switch capability types return `-EINVAL`, which may block discovery of later capabilities. Legacy TMU enable/disable failures can prevent port capability access.

## Test/Build Signals
Runtime signals include successful capability offsets on known routers, correct `-ENOENT` for absent caps, legacy Light/Eagle Ridge capability access, and no stale-read problems on Light Ridge after dummy reads.
