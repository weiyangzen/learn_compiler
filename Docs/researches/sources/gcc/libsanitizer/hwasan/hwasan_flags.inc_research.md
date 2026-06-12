# Research: sources/gcc/libsanitizer/hwasan/hwasan_flags.inc

## Purpose
This file is the single source of truth for HWASan-specific runtime flags. It lists each flag’s type, field name, default value, and help text, and is included multiple times with different macro definitions to generate struct fields, defaults, and parser registrations.

## Important APIs/Data Structures
The effective API is the repeated `HWASAN_FLAG(Type, Name, DefaultValue, Description)` entries. Substantive flags include tagging controls (`tag_in_malloc`, `tag_in_free`, `disable_allocator_tagging`, `random_tags`), reporting/exit behavior (`print_stats`, `halt_on_error`, `atexit`, `print_live_threads_info`), allocator fill and history settings, malloc bisection controls, syscall ABI strictness (`fail_without_syscall_abi`), and `fixed_shadow_base`.

## Control Flow
There is no runtime control flow in the file itself. Instead, `hwasan.cpp` includes it once to assign defaults and once to register parser options, while `hwasan_flags.h` includes it to declare the `Flags` struct fields.

## Dependencies
It depends on the surrounding includer defining `HWASAN_FLAG`; otherwise it deliberately raises `#error`.

## Integration Points
Allocator, startup, platform, and reporting code all consume fields originating here. For example, malloc/free tagging behavior, leak-exit policy, shadow placement, and memory-fill settings all trace back to this list.

## Risks
Because this file fans out into multiple generated contexts, malformed entries can break compilation in several places at once. Semantic drift is also a risk: flags can remain documented here even if some runtime paths only partially honor them.

## Test/Build Signals
The `#error "Define HWASAN_FLAG..."` guard is the immediate build signal. At runtime, `HWASAN_OPTIONS` parsing and help output are the user-visible signals that these entries were wired correctly.
