# Research: sources/llvm-project/compiler-rt/lib/ubsan/ubsan_interface.inc

## Purpose

`ubsan_interface.inc` lists the UBSan runtime symbols that must be exported or weakly exported from the full runtime.

## Important APIs and Data Structures

It uses `INTERFACE_FUNCTION` and `INTERFACE_WEAK_FUNCTION` macro entries for all `__ubsan_handle_*` handlers, default option/suppression hooks, `__ubsan_on_report`, and `__ubsan_get_current_report_data`.

## Control Flow

Build scripts or export-list generators define the interface macros, include this file, and receive one entry per public runtime symbol.

## Dependencies

It depends on includers defining compatible `INTERFACE_FUNCTION` and `INTERFACE_WEAK_FUNCTION` macros and on implementations providing matching symbols.

## Integration Points

The file ties handler declarations/definitions to compiler-rt symbol visibility, dynamic runtime exports, and ABI compatibility for instrumented objects.

## Risks

Missing entries cause link/runtime failures for instrumented code. Extra or renamed entries can affect ABI and platform export lists. Weak hooks must remain weak to allow user overrides.

## Test and Build Signals

Build signals are generated export lists and shared library symbols containing all listed entries. Runtime signals are instrumented objects resolving handlers and user-defined default hooks overriding weak defaults.
