# Research: sources/icecream/client/arg.cpp

## Purpose

This file is the client-side command-line classifier for Icecream compile jobs. Its job is to inspect a compiler invocation and decide which arguments stay local, which can be forwarded remotely, which extra files must be shipped, and whether the whole job must fall back to local execution.

## Important APIs/data structures

The exposed API is `int analyse_argv(const char * const *argv, CompileJob &job, bool icerun, std::list<std::string> *extrafiles)`, declared in `client.h`. Important local helpers are `should_always_build_locally`, `analyze_program`, `is_argument_with_space`, and `analyze_assembler_arg`. It also owns the global booleans `explicit_color_diagnostics` and `explicit_no_show_caret` that inform later compiler-output handling.

## Control flow

The control path starts by inferring the compiler and language, then walks the argv vector classifying each option into `Arg_Local`, `Arg_Remote`, or `Arg_Rest`. Along the way it sets flags for dependency generation, split DWARF, `-Winvalid`-style warning interactions, target triples, native-architecture expansion, PCH/modules/plugin handling, and many local-only escape hatches. After scanning, it identifies the input file, derives or validates the output file, injects follow-up options such as `-MF`, color diagnostics, `-fdirectives-only`, or a Clang `-target`, stores the final flag lists into `CompileJob`, and returns `RunFlags` bits such as `AlwaysLocal` or `FullJob`.

## Dependencies

The file depends heavily on the contracts in `client.h`: `CompileJob`, `ArgumentsList`, `RunFlags`, logging helpers, compiler-identification helpers, filesystem access helpers like `get_absfilename`, and environment-sensitive probes such as `compiler_get_arch_flags`. It also uses `access`, `stat`, and standard C/C++ runtime headers.

## Integration points

This parser sits at the front of the Icecream client pipeline. Its decisions determine whether later stages such as `call_cpp`, `build_local`, or `build_remote` receive a remote-capable job, a locally forced job, or extra files that need shipping. The `client/Makefile.am` file builds it into `libclient.a`, and `client.h` makes it callable from the rest of the client stack.

## Risks

The option surface is broad and heuristic. Misclassifying a compiler flag can produce wrong remote builds that still compile. The static state inside `analyze_assembler_arg` is another subtle risk because it persists across calls and assumes sequential parsing discipline. Many branches also rely on the presence of local files when deciding whether to ship plugins or headers, which can be fragile in unusual build setups.

## Test/build signals

The file has no direct unit test in the listed subset, so the available signals are indirect: successful build into `libclient.a`, downstream client tests invoked by top-level make targets, and CI runs in `.cirrus.yml` and `.travis.yml` that exercise the compiled client path.
