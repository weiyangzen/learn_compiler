# Research: sources/llvm-project/compiler-rt/lib/dfsan/CMakeLists.txt

## Purpose
Defines CMake build wiring for DataFlowSanitizer runtime objects, aliases, flags, and architecture-specific libraries.

## Important APIs/Data Structures
- CMake commands: `include_directories`, `set`, `append_rtti_flag`, `append_list_if`, `add_compiler_rt_component`, `foreach`, `add_compiler_rt_runtime`, `add_sanitizer_rt_symbols`, `add_dependencies`, `endforeach`, `add_custom_target`, `add_custom_command`, `install`.

## Control Flow
CMake evaluates platform and architecture conditionals, builds source and flag lists, then registers compiler-rt libraries or tests through the surrounding build helper macros.

## Dependencies
- depends on sanitizer_common/runtime support APIs.
- depends on surrounding compiler-rt CMake helper macros and configured architecture variables.

## Integration Points
Integrates with the broader compiler-rt CMake layer by registering runtime objects, shared/static libraries, aliases, or tests for supported architectures.

## Risks
- incorrect architecture filters, flags, or dependency lists can silently omit runtime objects or build them for unsupported targets.

## Test/Build Signals
- source file size observed: 73 lines.
- build signal comes from successful CMake configuration and generated compiler-rt targets for supported architectures.
