# Research: sources/libunwind/include/libunwind_i.h

## Purpose
This header is the central internal infrastructure header for libunwind. It gathers config defines, ELF/endianness policy, optional thread-safety wrappers, lock helpers, dynamic-info support, emergency allocation macros, and target-private includes that the implementation depends on.

## Important APIs/Data Structures
- Caching policy macro `UNWI_DEFAULT_CACHING_POLICY`.
- Endianness helpers: `UNW_ELFCLASS32/64`, `UNW_LITTLE_ENDIAN`, `UNW_BIG_ENDIAN`, `UNW_BYTE_ORDER`, `byte_order_*`.
- Concurrency helpers: `mutex_*`, `define_lock`, `lock_acquire`, `lock_release`, `intrmask_t`, `unwi_full_mask`.
- Emergency allocation: `SOS_MEMORY_SIZE`, `GET_MEMORY`.
- Dynamic-info entry points: `unwi_find_dynamic_proc_info`, `unwi_extract_dynamic_proc_info`, `unwi_put_dynamic_unwind_info`, `unwi_dyn_remote_find_proc_info`, `unwi_dyn_remote_put_unwind_info`, `unwi_dyn_validate_cache`.
- Shared structures: `elf_image`, `elf_dyn_info`.
- Globals: `_U_dyn_info_list`, `_U_dyn_info_list_lock`, `unwi_debug_level`, `unw_page_size`.

## Control Flow
- At compile time it selects endianness, ELF header sources, and default caching policy.
- At runtime, callers use the lock/signal macros to protect global state, the dynamic-info helpers to resolve registered unwind info, and emergency memory helpers when normal allocation may be unsafe.
- It finally includes `tdep/libunwind_i.h`, which completes the target-specific internal view.

## Dependencies
- Pulls in `config.h`, `compiler.h`, `libunwind.h`, pthreads, signals, mmap, ELF headers, endian headers, and the generated target-private header tree.

## Integration Points
- Nearly every internal source file depends on this header, making it the main bridge between configure-generated platform knowledge and implementation code.
- It ties together dynamic unwind registration, ELF metadata loading, locking, page alignment, and target-private machinery.

## Risks
- Because it centralizes many unrelated concerns, small changes can have broad impact.
- The weak pthread linkage and optional signal masking are subtle concurrency mechanisms that are easy to misuse.
- Endianness or ELF-detection mistakes here would propagate into remote readers, DWARF parsing, and dynamic-info handling.

## Test/Build Signals
- Signals are pervasive: compile success across platforms, correct locking behavior, and functional local/remote unwinding all depend on this header.
- Many CI failures caused by configuration drift would surface here first.
