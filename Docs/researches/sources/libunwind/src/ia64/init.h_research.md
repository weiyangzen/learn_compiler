# Research: sources/libunwind/src/ia64/init.h

## Purpose
- This private header contains `common_init()`, the shared cursor initialization routine used by both local and remote IA-64 cursor constructors.
- It centralizes the initial location map, cache validation, and register-backing-store setup so `Ginit_local.c` and `Ginit_remote.c` do not duplicate it.

## Important APIs/Data Structures
- The only significant API is the `static ALWAYS_INLINE int common_init(struct cursor *c, unw_word_t sp, unw_word_t bsp)` helper.
- It populates cursor fields such as `cfm_loc`, `loc[]` entries for preserved registers, `nat_bitnr[]`, `sp`, `psp`, `bsp`, initial RBS area metadata, and proc-info or script-cache validity flags.

## Control Flow
- The helper first validates unwind caches when caching is enabled, then assigns canonical locations for preserved registers, NaT slots, and key floating-point registers.
- It reads the current IP, CFM, PR, and BSPSTORE through `ia64_get()`, initializes the first RBS area using `rbs_get_base()`, and finally resets signal-frame, ABI-marker, and script-cache hints to a clean starting state.

## Dependencies
- The header depends on `unwind_i.h` plus helpers such as `ia64_validate_cache()`, `ia64_get()`, `rbs_get_base()`, and `ia64_strloc()`.
- Because it is inlined into multiple translation units, it also depends on those units including whatever platform-specific context or accessor definitions are needed for `ia64_get()` to compile.

## Integration Points
- Both `unw_init_local()` and `unw_init_remote()` route through this helper after they derive the initial `sp` and `bsp` values for their target context.
- The rest of the backend assumes the cursor fields seeded here are present before save-location discovery, register access, or stepping begins.

## Risks
- This helper establishes the cursor's invariants. A bug here poisons almost every later operation, often far from the actual initialization site.
- Because it is an inline header, changes can affect multiple objects at once and may not be obvious from link-level inspection.

## Test/Build Signals
- The build signal is successful inlining into both local and remote init paths without missing helper definitions.
- Runtime signals are a coherent cursor immediately after init, valid first-frame register locations, and a plausible initial RBS area.
