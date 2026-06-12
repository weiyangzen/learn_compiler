# Research: sources/gcc/libstdc++-v3/src/experimental/Makefile.in

## Purpose
This is the generated Automake makefile template for the experimental library subtree. It materializes the `Makefile.am` intent with configure substitutions, libtool rules, install/uninstall targets, and concrete dependency wiring.

## Important APIs/Data Structures
- Generated variables such as `filesystem_lib`, `backtrace_lib`, `AM_CXXFLAGS`, `CONFIG_CXXFLAGS`, `WARN_CXXFLAGS`
- Source/library definitions for `libstdc++exp.la`
- Generated rules for `Makefile`, `install-toolexeclibLTLIBRARIES`, `clean-*`, and `libstdc++exp.la`

## Control Flow
The file encodes generated build control:
1. Configure substitutions expand feature toggles and tool paths.
2. `libstdc++exp.la` is linked from `$(libstdc__exp_la_OBJECTS)` plus configured dependency archives.
3. Automake-generated maintenance rules rebuild `Makefile.in`/`Makefile` through `automake` and `config.status`.
4. Install/uninstall/clean targets route through libtool and automake helpers.

## Dependencies
- Generated from `Makefile.am`, `fragment.am`, `configure`, and automake/autoconf infrastructure.
- Uses substituted toolchain variables like `LIBTOOL`, `CXX`, `MKDIR_P`, and `INSTALL`.

## Integration Points
- This is the concrete build artifact consumed by `make` in configured trees.
- Mirrors the experimental library composition and per-feature link wiring from `Makefile.am`.

## Risks
- Because it is generated, manual edits are not durable.
- Drift between `Makefile.am` intent and generated output can hide if regeneration is stale.
- Feature toggles materially affect linked dependencies.

## Test/Build Signals
- The generated file shows the configured final values for optional filesystem/backtrace linkage.
- Validation is successful configure+make operation, install/uninstall behavior, and regeneration from `Makefile.am`.
