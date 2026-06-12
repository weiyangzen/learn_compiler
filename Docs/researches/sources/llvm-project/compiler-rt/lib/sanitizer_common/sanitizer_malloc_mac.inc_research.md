# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_malloc_mac.inc

## Purpose
`sanitizer_malloc_mac.inc` is the reusable Darwin malloc-zone interception implementation included by sanitizer allocator runtimes. It replaces system malloc entry points with sanitizer allocator hooks and exposes a `malloc_zone_t` compatible sanitizer zone.

## Important APIs/Data Structures
- `sanitizer_malloc_introspection_t` extends `malloc_introspection_t` with allocator enumeration version, allocator pointer, and allocator size fields.
- Interceptors cover `malloc_create_zone`, `malloc_destroy_zone`, `malloc_default_zone`, `malloc_zone_from_ptr`, purgeable APIs, `malloc_set_zone_name`, `malloc`, `free`, sized free variants, `realloc`, `calloc`, `valloc`, `malloc_good_size`, and `posix_memalign`.
- Zone callbacks include `__sanitizer_mz_size`, `__sanitizer_mz_malloc`, `__sanitizer_mz_calloc`, `__sanitizer_mz_valloc`, `__sanitizer_mz_free`, `__sanitizer_mz_realloc`, `__sanitizer_mz_destroy`, and `__sanitizer_mz_memalign`.
- `DlsymAlloc` handles early allocations before the sanitizer allocator is initialized.
- `InitMallocZoneFields` fills `sanitizer_zone` and its introspection table; `ReplaceSystemMalloc` registers it.

## Control Flow
The include first validates that it is compiled only on Apple platforms. Interceptors enter through `COMMON_MALLOC_ENTER` and dispatch to sanitizer-specific `COMMON_MALLOC_*` macros supplied by the includer. Zone creation copies the sanitizer zone into a protected private zone but intentionally does not register it. Default-zone queries return `sanitizer_zone`, and pointer lookup claims pointers whose size callback recognizes them.

For malloc-zone callbacks, allocation requests call the same common macros; `calloc` and `free` additionally handle early `dlsym` allocator state. Realloc of an unknown pointer reports an unknown realloc rather than copying inaccessible memory. The introspection block supplies enumeration, locking, statistics, and optional sanitizer-specific extra initialization.

## Dependencies
This file depends on Apple `<malloc/malloc.h>`, CoreFoundation availability macros, `interception`, `sanitizer_allocator_dlsym.h`, `sanitizer_mac.h`, and a set of includer-defined macros such as `COMMON_MALLOC_NAMESPACE`, `COMMON_MALLOC_MALLOC`, `COMMON_MALLOC_FREE`, `COMMON_MALLOC_ZONE_NAME`, and enumeration/stat hooks.

## Integration Points
AddressSanitizer and other allocator-owning sanitizers include this file to become Darwin's default malloc zone and intercept standard allocation APIs. `sanitizer_mac.cpp` declares and maintains `sanitizer_zone` and protects default-zone ordering through `MprotectMallocZones`.

## Risks
Darwin malloc zones are ABI-sensitive; field order in `sanitizer_malloc_introspection_t` and `malloc_zone_t` initialization must remain compatible. Early allocation handling is fragile because `dlsym` can allocate before sanitizer initialization. Unknown-pointer realloc cannot be emulated safely and must report. Optional macro hooks must be defined consistently by includers or compilation intentionally fails.

## Test/Build Signals
Build signals include all Apple sanitizer allocator runtimes that include this file with different macro configurations. Runtime tests should verify default-zone replacement, standard malloc/free/realloc/calloc/valloc/posix_memalign interception, zone creation/destruction behavior, zone-name setting, malloc-zone pointer lookup, early `dlsym` allocation, statistics/introspection callbacks, and sized-free interception where enabled.
