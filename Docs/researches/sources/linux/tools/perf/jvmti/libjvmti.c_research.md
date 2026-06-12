# Research: sources/linux/tools/perf/jvmti/libjvmti.c

## Purpose

`libjvmti.c` is the actual JVMTI agent entry-point implementation. It registers callbacks for compiled Java methods and dynamic generated code, translates JVMTI metadata into perf jitdump records, and optionally emits source line information for JITted code.

## Important APIs/Data Structures

- `Agent_OnLoad()` initializes the jitdump writer, obtains a JVMTI environment, requests capabilities, installs callbacks, and enables JVMTI events.
- `Agent_OnUnload()` closes the jitdump writer.
- `compiled_method_load_cb()` handles `JVMTI_EVENT_COMPILED_METHOD_LOAD`.
- `code_generated_cb()` handles `JVMTI_EVENT_DYNAMIC_CODE_GENERATED`.
- `has_line_numbers` records whether line-number/source-file capabilities were successfully enabled.
- `jvmti_agent` is the opaque handle returned by `jvmti_open()`.
- Under `HAVE_JVMTI_CMLR`, helper functions parse compiled-method-load inline records and line-number tables into `jvmti_line_info_t` arrays.

## Control Flow

`Agent_OnLoad()` opens the jitdump file, requests JVMTI version 1, enables compiled-method-load capability, optionally enables line-number/source-file capabilities when the JVM location format is BCI, registers `CompiledMethodLoad` and `DynamicCodeGenerated` callbacks, and enables both events. When a compiled method loads, `compiled_method_load_cb()` finds the declaring class and method name/signature, optionally gathers line table records and source file names, writes debug info first, then writes the code record using a symbol string made from class signature, method name, and method signature. Dynamic generated code bypasses class/method metadata and writes a code record using the supplied name. On unload, `Agent_OnUnload()` calls `jvmti_close()`.

## Dependencies

- JVMTI and JNI APIs from `jvmti.h`.
- Optional `jvmticmlr.h` when `HAVE_JVMTI_CMLR` is defined.
- `jvmti_agent.h` for jitdump writer calls and line-info type.
- libc allocation/string helpers and `err.h` warnings.
- Linux compiler annotations and `strlcpy`.

## Integration Points

- Loaded by a JVM as a native agent through `Agent_OnLoad`.
- Feeds generated code and debug metadata into `jvmti_agent.c`, which writes perf-compatible jitdump files.
- The line-info path integrates JVMTI class signatures/source file names with perf's source annotation support.

## Risks

- If `jvmti_open()` succeeds but later initialization fails, some failure paths return without closing the jitdump writer.
- Line-number support is optional and gated by both compile-time `HAVE_JVMTI_CMLR` and runtime JVMTI capabilities.
- `compiled_method_load_cb()` uses variable-length stack storage for the combined symbol string; extremely long class/method signatures could stress stack usage.
- Source file lookup allocates per-line names and must free both JVMTI-allocated and libc-allocated memory carefully.
- Only the leaf method from inline PC stack info is used; caller inline frames are currently ignored.

## Test/Build Signals

- Build requires JVMTI headers and, when enabled, CMLR headers.
- JVM startup with the agent should enable compiled method and dynamic code callbacks without JVMTI errors.
- Verbose warnings from `print_error()` identify missing capabilities or failed JVMTI calls.
- Perf report/annotate should resolve JITted Java symbols from generated jitdump records.
