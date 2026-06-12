# Research: sources/linux/rust/macros/module.rs

## Purpose
This file implements `module!`, the macro that turns Rust module metadata and a Rust `Module` type into kernel module init/exit glue, `.modinfo` records, and optional module parameter descriptors.

## Important APIs/Data Structures
`ModuleInfo` parses ordered fields such as `type`, `name`, `authors`, `description`, `license`, `alias`, `firmware`, `imports_ns`, and `params`. `Parameter` parses module parameter definitions. `ModInfoBuilder` emits modinfo byte strings and parameter-related token streams. `parse_ordered_fields!` enforces required fields and canonical ordering.

## Control Flow
Parsing accepts fields in arbitrary discovery order but validates duplicates, unknown keys, required keys, and final ordering. Expansion normalizes the module name for identifiers, emits metadata strings for built-in and loadable modules, emits parameter metadata and `KernelParam` statics, reads `RUST_MODFILE` for built-in file metadata, and generates nested private init modules. Loadable modules expose `init_module` and `cleanup_module`; built-ins emit initcall pointers or arch-specific relative assembly. `__init` runs `<LocalModule as InPlaceModule>::init` into static storage, and `__exit` drops it.

## Dependencies
It uses `syn`, `quote`, `proc_macro2`, `CString`, helper `AsciiLitStr`, kernel module parameter APIs, `pin_init::PinInit`, and kernel bindings such as `__this_module` and `kernel_param`.

## Integration Points
The output ties Rust module code to kernel loader expectations, modinfo tooling, parameter parsing, and built-in initcall sections. It defines `THIS_MODULE`, `LocalModule`, module metadata, and a `module_parameters` namespace used by module code.

## Risks
The macro is sensitive to field ordering, environment variable availability, section names, target relocation configuration, and supported parameter types. Generated statics and raw pointers must match C kernel layout exactly. The `param_ops_path` panic is unreachable only if parsing restricts types consistently.

## Test/Build Signals
Strong signals include building a loadable Rust module, building a built-in Rust module, inspecting `.modinfo`, verifying parameter accessors, and ensuring init failure returns a kernel errno while successful init later invokes drop on exit.
