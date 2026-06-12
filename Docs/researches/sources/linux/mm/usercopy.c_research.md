# Research: sources/linux/mm/usercopy.c

## Purpose

`usercopy.c` implements the runtime validation used by hardened usercopy before copying memory between kernel and user space. Its job is to reject suspicious kernel object ranges that could expose kernel memory to userspace or allow userspace data to overwrite unintended kernel memory. It validates stack ranges, heap/slab ranges, vmalloc/kmap ranges, bogus pointers, address wraparound, and kernel text mappings.

## Important APIs/Data Structures

- `__check_object_size(const void *ptr, unsigned long n, bool to_user)` is the exported central validator called by usercopy paths.
- `usercopy_abort()` emits an emergency diagnostic and terminates with `BUG()` when a violation is detected.
- `validate_usercopy_range` is a static key controlling whether usercopy range validation is active.
- `check_stack_object()` classifies a range using `NOT_STACK`, `GOOD_FRAME`, `GOOD_STACK`, and `BAD_STACK`.
- `check_heap_object()` delegates slab validation to `__check_heap_object()` and validates kmap, vmalloc, and compound page allocations.
- Boot-time handling is provided by `parse_hardened_usercopy()` for `hardened_usercopy=` and `set_hardened_usercopy()` as a `late_initcall`.

## Control Flow

The primary path is `__check_object_size()`. Zero-length copies return immediately. Non-zero copies first go through `check_bogus_address()` to reject wrapping ranges and null or zero-size pointers. Then `check_stack_object()` determines whether the object lies within the current task stack. Valid stack-frame or stack-contained objects are accepted immediately, while malformed stack ranges abort.

Non-stack objects are checked as heap-like objects. `check_heap_object()` first handles `kmap` addresses by enforcing a single-page bound. It then handles vmalloc addresses, when page faults are enabled, by locating the backing `vmap_area` and verifying the requested range fits. For direct-mapped kernel addresses, it resolves the page and either invokes slab-specific usercopy checks or validates compound page allocation boundaries.

Finally, `check_kernel_text_object()` rejects ranges overlapping `_stext.._etext` and, if the architecture has a distinct linear alias for kernel text via `lm_alias()`, rejects that alias as well.

## Dependencies

This file depends on core MM and allocator interfaces from `linux/mm.h`, `linux/slab.h`, `linux/vmalloc.h`, highmem/kmap helpers, current task stack helpers, static keys, and architecture section symbols from `asm/sections.h`. It also includes local `"slab.h"` for allocator-specific usercopy validation.

## Integration Points

The code is integrated into copy-to-user and copy-from-user hardening through `__check_object_size()` and the exported `validate_usercopy_range` static key. Slab integration relies on cache metadata such as usercopy whitelist ranges handled by `__check_heap_object()`. Boot integration is via the `hardened_usercopy=` kernel parameter and late init static-branch setup.

## Risks

Range arithmetic is security-sensitive. The code explicitly handles wrapping and partial stack overlap, but any caller passing an imprecise pointer/length can still trigger a fatal abort. Vmalloc checking is skipped while page faults are disabled, so callers in that state rely on other validation. Non-compound page allocations cannot be fully bounded because they may be part of larger allocations. Architecture-specific stack-frame and kernel-text alias behavior must be correct for the hardening guarantee to hold.

## Test/Build Signals

Compile-time behavior depends on `CONFIG_HARDENED_USERCOPY_DEFAULT_ON`, `CONFIG_ARCH_HAS_CURRENT_STACK_POINTER`, `CONFIG_STACK_GROWSUP`, and architecture stack-frame support. Runtime signals include emergency log messages from `usercopy_abort()` and kernel `BUG()` on violations. Boot testing can exercise `hardened_usercopy=on/off` and confirm `validate_usercopy_range` static branch state. Functional coverage should include stack objects, slab whitelist boundaries, vmalloc/kmap ranges, null pointers, wrapped ranges, and kernel text addresses.
