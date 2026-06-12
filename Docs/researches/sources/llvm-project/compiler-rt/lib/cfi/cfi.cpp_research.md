# Research: sources/llvm-project/compiler-rt/lib/cfi/cfi.cpp

## Purpose
Implements the cross-DSO Control Flow Integrity runtime, including shadow mapping, DSO discovery, and runtime check dispatch.

## Important APIs/Data Structures
- functions: `GetShadow`, `GetShadowSize`, `SetShadowSize`, `MemToShadowOffset`, `ShadowValue`, `is_invalid`, `is_unchecked`, `get_cfi_check`, `load`, `ShadowBuilder::Start`, `ShadowBuilder::AddUnchecked`, `ShadowBuilder::Add`, `ShadowBuilder::Install`, `find_cfi_check_in_dso`, `dl_iterate_phdr_cb`, `UpdateShadow`, `InitShadow`, `CfiSlowPathCommon`, and 6 more.
- types/classes: `ShadowValue`, `ShadowBuilder`.
- typedefs: `Elf_Phdr`, `Elf_Ehdr`, `Elf_Addr`, `Elf_Sym`, `Elf_Dyn`.
- macros: `ElfW64_Dyn`, `ElfW64_Sym`, `ElfW32_Dyn`, `ElfW32_Sym`, `kCfiShadowLimitsStorageSize`.

## Control Flow
Initialization allocates a shadow table, iterates loaded ELF objects, records unchecked or checked address ranges, installs the shadow read-only, and slow-path checks decode the target address to a DSO check function or failure handling.

## Dependencies
- includes `assert.h`, `elf.h`, `sanitizer_common/sanitizer_common.h`, `sys/link_elf.h`, `link.h`, `string.h`, `stdlib.h`, `sys/mman.h`, `interception/interception.h`, `sanitizer_common/sanitizer_flag_parser.h`, `ubsan/ubsan_init.h`, `ubsan/ubsan_flags.h`, `ubsan/ubsan_handlers.h`.
- conditional compilation: `SANITIZER_FREEBSD`, `SANITIZER_LINUX`, `SANITIZER_WORDSIZE == 64`, `CFI_ENABLE_DIAG`, `SANITIZER_LOONGARCH64`, `SANITIZER_LINUX || SANITIZER_FREEBSD || SANITIZER_NETBSD`, `SANITIZER_NETBSD`, `!SANITIZER_CAN_USE_PREINIT_ARRAY`, `SANITIZER_CAN_USE_PREINIT_ARRAY`.
- depends on sanitizer_common/runtime support APIs.

## Integration Points
Integrated with UBSan/CFI instrumentation, sanitizer_common platform services, ELF loader metadata, and cross-DSO runtime check callbacks.

## Risks
- shadow encoding, DSO iteration, memory protection, and loader races are security-sensitive and can turn into false accepts or crashes.

## Test/Build Signals
- source file size observed: 480 lines.
- validated by CFI/UBSan runtime tests covering cross-DSO checks and loader interactions.
