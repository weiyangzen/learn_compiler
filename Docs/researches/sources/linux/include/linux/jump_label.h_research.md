# Research: sources/linux/include/linux/jump_label.h

## Purpose
`jump_label.h` defines Linux static keys and jump labels: dynamic branches that can be patched at runtime for near-zero overhead in the common state. It also provides fallback behavior when architecture/toolchain jump-label support is absent.

## Important APIs and Data Structures
Core types are `struct static_key`, `struct static_key_true`, `struct static_key_false`, and, with `CONFIG_JUMP_LABEL`, `struct jump_entry`. Definition macros include `DEFINE_STATIC_KEY_TRUE/FALSE`, array variants, RO variants, and config-dependent variants. Runtime APIs include `static_branch_likely()`, `static_branch_unlikely()`, `static_branch_enable()`, `static_branch_disable()`, refcounted `static_branch_inc()/dec()`, static-key count/enabling helpers, and arch transform hooks.

## Control Flow
With jump labels enabled, the compiler/assembler emits jump-table entries and architecture static-branch sequences. Runtime enable/disable updates the key count and patches NOPs to jumps or jumps to NOPs. Without jump labels, static branches reduce to atomic counter checks with likely/unlikely annotations.

## Dependencies
Dependencies include compiler helpers, cleanup guards, atomic operations, bug/warn infrastructure, and architecture `asm/jump_label.h` definitions. Relative jump-entry support changes how code, target, and key addresses are decoded.

## Integration Points
Static keys are used throughout hot paths for optional features, tracing, debugging, and runtime policy. Architecture code implements instruction patching and text reservation checks. Module code participates through jump-entry/key linkage.

## Risks
The header explicitly deprecates direct `struct static_key` usage and `static_key_true/false()` in favor of typed wrappers. Branch toggling is a slow path with machine-wide synchronization, so user-controlled high-frequency changes should be deferred. Type mismatches intentionally call `____wrong_branch_error()`.

## Test/Build Signals
Build signals include both `CONFIG_JUMP_LABEL=y` and fallback builds, plus architectures with relative jump entries. Runtime signals include static key selftests, module load/unload patching, text-poke safety, and refcount enable/disable semantics.
