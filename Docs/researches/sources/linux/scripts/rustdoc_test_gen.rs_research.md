# Research: sources/linux/scripts/rustdoc_test_gen.rs

## Purpose
`rustdoc_test_gen.rs` converts saved Rust doctest bodies into generated Rust and C KUnit test sources for the kernel crate.

## Important APIs/Data Structures
`find_real_path()` maps rustdoc's underscore-encoded file names back to real `rust/kernel/...rs` paths, using a mutable `Vec<PathBuf>` for candidates. `main()` accumulates `rust_tests`, C declarations, and C `KUNIT_CASE()` entries before writing `rust/doctests_kernel_generated.rs` and `rust/doctests_kernel_generated_kunit.c`.

## Control Flow
The program reads and sorts `rust/test/doctests/kernel` entries. For each name shaped like `{file}_{line}_{number}`, it resolves the real source path once per file, builds a stable KUnit test name without the line number, reads the doctest body, computes the line anchor offset, emits Rust wrapper code with KUnit-aware `assert!` and `assert_eq!`, and emits matching C suite registration.

## Dependencies
It depends on `srctree`, filesystem layout under `rust/kernel`, KUnit Rust bindings/macros, and rustdoc builder output naming. It uses only the Rust standard library.

## Integration Points
The generated Rust file provides no-mangle extern test functions; the generated C file registers them in a `rust_doctests_kernel` KUnit suite. This bridges rustdoc examples into the kernel test harness.

## Risks
Path ambiguity from underscores causes a deliberate panic. The macro overrides do not make assertions from other threads fail the owning KUnit test. Generated line anchors depend on wrapper layout and the presence of `fn main() {` in saved bodies.

## Test/Build Signals
Successful generation creates two files with a nonempty KUnit case list when doctests exist. Build failures or panics usually indicate missing doctest files, ambiguous paths, or rustdoc output changes.
