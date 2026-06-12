# Research: sources/linux/arch/powerpc/mm/book3s64/internal.h

## Purpose
Defines a very small internal coordination interface for Book3S64 MMU implementation files. Its main job is to expose static-key-backed feature toggles for stress and preload behavior without making every caller know the underlying jump-label details.

## Important APIs/Data Structures
- `stress_slb()`, `stress_hpt()`, and `slb_preload_disabled()`: inline accessors over static keys.
- `DECLARE_STATIC_KEY_FALSE(stress_slb_key)`, `stress_hpt_key`, and `no_slb_preload_key`: the jump-label state these accessors wrap.
- `hpt_do_stress()`: forward declaration for the stress hook implemented in `hash_utils.c`.

## Control Flow
There is no independent runtime flow in the header itself. Including files call the inline helpers in hot paths, and the helpers resolve to static-branch checks. Boot code in `hash_utils.c` decides whether to enable each static key based on early parameters and stress settings.

## Dependencies
- Backed by jump-label infrastructure from `<linux/jump_label.h>`.
- The declared booleans and static keys are defined and activated in `hash_utils.c`.

## Integration Points
- `hash_64k.c` uses `stress_hpt()` to decide whether to trigger post-insert stress behavior.
- Hash and SLB management code consult these helpers instead of reading global booleans directly.
- `hpt_do_stress()` is the only functional symbol declared here and is implemented by the central hash control file.

## Risks
- Because these helpers are inlined into hot paths, any mismatch between declarations here and definitions elsewhere becomes a silent logic error rather than a link-time abstraction boundary.
- Static keys change generated code shape at runtime, so misuse would affect performance-sensitive MMU fault paths.

## Test/Build Signals
- The file has no runtime output of its own; signals come indirectly from early boot enabling or not enabling the associated static branches.
- Build success confirms that the declarations still match the definitions in the implementation files.
