# Research: sources/linux/scripts/generate_rust_analyzer.py

## Purpose
This Python host script generates a `rust-project.json` description for `rust-analyzer` from the kernel Rust build layout. It models sysroot crates, in-tree Rust support crates, generated bindings crates, Rust host scripts, and Rust crate roots found in samples, drivers, or an external tree.

## Important APIs/Data Structures
The core API is `generate_crates(srctree, objtree, sysroot_src, external_src, cfgs, core_edition)`, which returns a list of crate dictionaries. TypedDicts `Dependency`, `Source`, `Crate`, `ProcMacroCrate`, and `CrateWithGenerated` document the JSON shape. Helpers include `invoke_rustc()` for `RUSTC --print` queries and `args_crates_cfgs()` for per-crate `--cfg` overrides.

## Control Flow
`main()` parses paths and options, configures logging, calls `generate_crates()`, and dumps JSON. `generate_crates()` reads generated rustc cfgs from `objtree/include/generated/rustc_cfg`, registers sysroot crates first, then kernel Rust support crates, then generated crates with `OBJTREE` and source include dirs. It scans `scripts/*.rs` only when the script is listed in `scripts/Makefile` as a Rust host tool, and scans `samples` and `drivers` or `exttree` for crate-root `.rs` files referenced by nearby `Makefile` or `Kbuild`.

## Dependencies
It depends on Python `argparse`, `json`, `pathlib`, and `subprocess`, the `RUSTC` environment variable, generated object-tree Rust cfg files, sysroot sources, and kernel Makefile/Kbuild conventions.

## Integration Points
The output is consumed by `rust-analyzer`. Build integration passes `srctree`, `objtree`, sysroot paths, crate cfgs, and core edition from Kbuild Rust rules.

## Risks
The crate graph is manually encoded and can drift from Rust crate dependencies. `RUSTC` and generated cfg files must exist. The Makefile root detection is text-based and may miss nonstandard crate targets.

## Test/Build Signals
Useful signals are valid JSON output, rust-analyzer loading without unresolved sysroot/kernel crates, successful `RUSTC --print crate-name`, and no missing `include/generated/rustc_cfg` or proc-macro dylib path errors.
