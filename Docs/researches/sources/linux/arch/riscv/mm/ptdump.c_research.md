# Research: sources/linux/arch/riscv/mm/ptdump.c

## Purpose
This file implements the RISC-V page-table dump and writable-plus-executable scan infrastructure. It formats contiguous mappings into readable ranges for debugfs and reuses the same walker to detect insecure W+X kernel mappings.

## Important APIs/Data Structures
`struct pg_state` tracks the current contiguous range, page-table level, physical address progression, and W+X accounting. `struct addr_marker` names important virtual-address boundaries such as fixmap, vmalloc, linear map, KASAN shadow, modules, and the kernel image. `struct ptd_mm_info` binds an `mm_struct`, marker table, and dump range. The file defines `note_page_*` callbacks for each page-table level and exports the high-level checks through `ptdump_check_wx()`.

## Control Flow
Initialization in `ptdump_init()` fills the runtime marker addresses, adjusts displayed level names based on enabled page-table depth, accumulates bit masks for each level, and creates debugfs files such as `kernel_page_tables` and optionally `efi_page_tables`. A debugfs read enters `ptdump_show()`, which calls `ptdump_walk()`. That sets up a `ptdump_state`, then `ptdump_walk_pgd()` feeds page-table entries to `note_page()`, which groups adjacent entries with identical protection/level state and emits them when continuity breaks. `ptdump_check_wx()` runs the same walk without a `seq_file`, instead counting W+X pages and warning on the first insecure mapping.

## Dependencies
The code depends on generic `linux/ptdump.h`, `seq_file`, `debugfs`, EFI MM state when enabled, KASAN address constants, and the architecture's page protection bits such as `_PAGE_EXEC`, `_PAGE_WRITE`, `_PAGE_SOFT`, and optional 64-bit Svpbmt/NAPOT bits. It also depends on `kernel_map.virt_addr` and other layout constants for marker placement.

## Integration Points
This is diagnostic infrastructure used by debugfs and by the architecture-wide W+X self-check path. It ties together architecture page-bit definitions, the generic page-table dump walker, and boot/runtime address-space layout conventions.

## Risks
The tool is read-only, but its value depends on correctly interpreting architecture-specific bits and page-table folding. Mislabeling levels or marker ranges would mislead debugging and security inspection. The W+X scan intentionally warns only once for the first insecure range while still counting affected pages, so it is useful as a detector but not a full root-cause mechanism by itself.

## Test/Build Signals
Visible signals include `device_initcall(ptdump_init)`, debugfs nodes, and kernel log output from `ptdump_check_wx()`. Build behavior changes with `CONFIG_EFI`, `CONFIG_KASAN`, `CONFIG_SPARSEMEM_VMEMMAP`, and `CONFIG_64BIT`. Successful dumps and a passing “no W+X pages found” message are the main runtime indicators.
