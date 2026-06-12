# Research: sources/linux/scripts/Makefile.lib

## Purpose
`Makefile.lib` is the shared flag and command library for Kbuild object compilation, linking, compression, image generation, objtool integration, and generated headers.

## Important APIs/data structures
It defines module naming helpers, target stems, `_c_flags`, `_rust_flags`, `_a_flags`, `c_flags`, `rust_flags`, `a_flags`, `cpp_flags`, `ld_flags`, sanitizer/profile flag application, objtool arguments, `multi_depend`, `normalize_path`, compile/link/archive/objcopy/compression commands, and offset-header generation helpers.

## Control flow
Included makefiles supply object context and config variables; this file computes per-target flags, applies instrumentation selections, sets module-vs-built-in defines, configures objtool, and exposes reusable `quiet_cmd_*`, `cmd_*`, and `rule_*` definitions. Later pattern rules in `Makefile.build`, `Makefile.modfinal`, and image makefiles invoke these commands.

## Dependencies
It depends on `Kbuild.include`, compiler/linker variables, sanitizer/profile flags exported by other `Makefile.*` fragments, objtool when configured, and compression/image helper scripts.

## Integration points
It is included by central build, module final, vmlinux, and package/image flows. It is the point where many global Kconfig choices become concrete command-line flags.

## Risks
Flag filtering order matters for per-object opt-outs. Objtool delayed-link behavior, LTO single-object conversion, and sanitizer/profile interactions are complex and can cause subtle build breakage.

## Test/build signals
Object builds should show correct `KBUILD_BASENAME`, `KBUILD_MODNAME`, instrumentation flags, objtool calls, dependency files, and reusable compression/image commands where invoked.
