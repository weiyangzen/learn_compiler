# Research: sources/llvm-project/lldb/source/DataFormatters/DumpValueObjectOptions.cpp

## Purpose

`DumpValueObjectOptions.cpp` implements the fluent option object that controls how `ValueObject` trees are printed. It captures depth limits, dynamic/synthetic value behavior, summaries, object descriptions, names/types/values visibility, one-line mode, pointer expansion, and related display policy.

## Important APIs and Data Structures

- `DumpValueObjectOptions` stores summary override, root name, helper callbacks, pointer-as-array state, maximum pointer/depth settings, dynamic/synthetic flags, formatting language, and many output booleans.
- The default constructor establishes normal value display defaults.
- The `ValueObject &` constructor seeds dynamic type, synthetic state, and preferred display language from the object.
- Setters return `DumpValueObjectOptions &` for chaining.
- `PointerAsArraySettings` is set by `SetElementCount()` or `SetPointerAsArray()`.

## Control Flow

Most methods directly set one field. `DisableObjectDescription()` resets several dependent options so object-description mode is fully disabled while summary display is restored. `SetShowSummary(false)` sets omit-summary depth to `UINT32_MAX`; enabling summaries resets the omit depth to zero. `SetRawDisplay()` disables synthetic values and summaries, ignores caps, shows names/values, disables type display names, and turns off one-line mode.

## Dependencies

The implementation depends on `DumpValueObjectOptions.h`, `ValueObject`, LLDB dynamic value and format enums, type summary pointers, and callback types defined in the header.

## Integration Points

Value-object printers and command paths such as variable/frame expression display use this object to pass display policy. It bridges command-line options, SB API behavior, and internal value-object printing.

## Risks

The fluent API makes option ordering matter when compound setters such as `SetRawDisplay()` or `DisableObjectDescription()` override multiple fields. Summary visibility is encoded as an omit-depth value, so callers must understand depth semantics. The `ValueObject` constructor assumes the object accurately reports dynamic/synthetic/display-language state.

## Test/Build Signals

Build signals include value-object printer compilation. Runtime signals include raw display, summary suppression/restoration, max depth/pointer depth behavior, synthetic and dynamic toggles, pointer-as-array display, hidden name/type/value options, and one-line mode decisions.
