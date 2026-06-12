# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/core_arch/src/arm/armclang.rs

## Purpose
This file implements ARM compiler-specific breakpoint intrinsics in a target-neutral Rust wrapper that can lower to `BKPT` on Thumb/AArch32 and `BRK` on AArch64.

## Important APIs/Data Structures
- `pub unsafe fn __breakpoint(val: i32)` is the sole public API.
- It is annotated with `#[rustc_args_required_const(0)]`, enforcing a compile-time constant immediate.
- Target-specific `call!` macros expand to:
  - `llvm_asm!("BKPT imm8")` on `target_arch = "arm"`
  - `llvm_asm!("BRK imm8")` on `target_arch = "aarch64"`

## Control Flow
- A default no-op `call!` macro is defined first so documentation builds on non-ARM architectures still compile.
- Architecture-specific `call!` macros shadow that default under the relevant `#[cfg]`.
- `constify_imm8!(val, call)` performs constant dispatch across the 8-bit immediate space.
- The function intentionally does not validate the full range beyond the 8-bit helper because panicking is not considered acceptable inside the intrinsic wrapper.

## Dependencies
- Uses legacy `llvm_asm!`.
- Depends on `constify_imm8!`.
- Under tests it uses `stdarch_test::assert_instr`.

## Integration Points
- Re-exported by `arm/mod.rs` and therefore available through the public ARM intrinsic namespace.
- Serves as the compiler-specific counterpart to architecture intrinsics, mirroring the `armclang` naming and documentation rather than the generic ACLE namespace.

## Risks
- The wrapper only supports `[0, 255]` immediates even though the linked ARM documentation allows larger values on A32/A64, so behavior is intentionally narrower than the vendor intrinsic contract.
- Out-of-range values are documented as undefined behavior.
- Use of inline assembly and breakpoint/trap instructions means misuse can immediately halt execution under a debugger or trap handler.

## Test/Build Signals
- `assert_instr` is architecture-specific, checking `bkpt` on ARM and `brk` on AArch64.
- The presence of a non-ARM fallback macro is a build-system accommodation signal, not a runtime feature.
