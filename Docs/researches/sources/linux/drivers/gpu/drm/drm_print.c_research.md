# Research: sources/linux/drivers/gpu/drm/drm_print.c

## Purpose

This file implements DRM logging and printer backends. It provides the global DRM debug-category bitmask, optional dynamic-debug class integration, `drm_printer` output targets, common printk wrappers, and helpers for dumping registers, bitfields, hex buffers, and coredump text.

## Important APIs/Data Structures

The global `__drm_debug` bitmask controls `DRM_UT_*` debug categories and is exported. When `CONFIG_DRM_USE_DYNAMIC_DEBUG` is enabled, `drm_debug_classes` and `drm_debug_bitmap` connect the same categories to dynamic debug.

Key exported functions are `drm_puts()`, `drm_printf()`, `drm_print_bits()`, `drm_dev_printk()`, `__drm_dev_dbg()`, `__drm_err()`, `drm_print_regset32()`, `drm_print_hex_dump()`, and backend callbacks such as `__drm_printfn_seq_file()`, `__drm_printfn_info()`, `__drm_printfn_dbg()`, `__drm_printfn_err()`, and coredump variants.

## Control Flow

`drm_printf()` formats through `drm_vprintf()` using the callback stored in the passed `struct drm_printer`. `drm_puts()` uses a dedicated string callback when available, otherwise falls back to formatted output. Debug printers first test `__drm_debug_enabled()` for the printer category before emitting through `__drm_dev_vprintk()`.

Coredump printers maintain a `struct drm_print_iterator`, skip bytes before the requested offset, copy into the destination when present, and track remaining bytes. Register dumping calculates the longest register name, then reads each MMIO register from the debugfs regset base. Hex dumping emits 16 bytes per line.

## Dependencies

The file depends on Linux printk, dynamic debug, debugfs regsets, seq files, MMIO `readl()`, module parameters, and DRM device/print headers. The actual `struct drm_printer` constructors and `drm_vprintf()` are declared in DRM headers used by callers.

## Integration Points

Most DRM core and driver logging macros eventually reach these helpers. Debugfs and coredump paths use the printer abstraction to share dumping logic across seq-file output, kernel logs, and captured buffers. Module parameter `drm.debug` configures debug categories globally.

## Risks

Debug output is category-gated but can still be noisy if broad masks are enabled. Coredump formatting may allocate temporary buffers with `GFP_KERNEL | __GFP_NOWARN | __GFP_NORETRY`; allocation failure silently truncates that formatted fragment. Register dumps assume the regset base and offsets are valid for MMIO reads.

## Test/Build Signals

Build signals include exported symbol availability and dynamic-debug class compilation under `CONFIG_DRM_USE_DYNAMIC_DEBUG`. Runtime signals include `drm.debug=` category filtering, seq-file/debugfs output correctness, coredump offset/length handling, and register/hex dump formatting.
