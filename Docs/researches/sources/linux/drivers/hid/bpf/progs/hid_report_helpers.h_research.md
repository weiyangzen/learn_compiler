# Research: sources/linux/drivers/hid/bpf/progs/hid_report_helpers.h

## Purpose
This generated header provides a macro language for composing HID report descriptors inside HID BPF programs. The manually maintained top section emits descriptor item bytes for collections, report IDs, sizes, counts, logical/physical ranges, usage pages, usages, units, and input/output/feature items; the generated section maps HID Usage Tables names to those byte-emitting primitives.

## Important APIs/Data Structures
- Compile-time validation helpers: `must_be()`, `i4()`, `i8()`, `i16()`, and `i32()` force immediate values into HID item-sized ranges and fail compilation when constants are out of bounds.
- Little-endian emitters: `LE16()` and `LE32()` expand validated integer values into descriptor byte lists.
- Descriptor grouping macros: `Collection()`, `CollectionPhysical()`, `CollectionApplication()`, `CollectionLogical()`, and `PushPop()` wrap variadic descriptor fragments with the matching HID start/end items.
- Main item macros: `Input()`, `Output()`, `Feature()`, plus `_i16` variants, emit HID main-item tags and data bytes. Flag constants such as `Const`, `Var`, `Arr`, `Abs`, `Rel`, `Null`, and `Buff` are intended for bitwise composition.
- Global/local item macros: `ReportId()`, `ReportSize()`, `ReportCount()`, logical/physical min/max macros, `UsageMinimum_*()`, `UsageMaximum_*()`, `UsagePage_*()`, and `Usage_*()` form the descriptor metadata layer.
- Unit helpers: `Unit()`, `Unit_i8()`, `Unit_i16()`, `Unit_i32()`, `UnitExponent()`, and unit constants such as `cm`, `rad`, `deg`, and `in`.
- `FixedSizeVendorReport(bytes_)` emits a vendor-specific padding input report with report ID `0xac` so a replacement descriptor can advertise a maximum report size at least as large as the original device report.
- The generated catalog defines usage pages such as `UsagePage_GenericDesktop`, `UsagePage_KeyboardKeypad`, `UsagePage_Consumer`, and `UsagePage_FIDOAlliance`, plus thousands of `Usage_*` aliases over `Usage_i8()`, `Usage_i16()`, or `Usage_i32()`.

## Control Flow
The file has no runtime control flow. Its behavior is preprocessor expansion into static byte initializers, typically a `static const __u8` HID report descriptor. A caller sequences macros in HID descriptor order: choose a usage page and top-level usage, open a collection, emit report ID/range/count/usage/input/output/feature items, and let collection macros append `EndCollection`. Validation occurs during compilation through `_Static_assert` embedded in expression context.

## Dependencies
- Requires kernel-style fixed-width integer typedefs `__u8`, `__u16`, and `__u32` to be visible before macro use.
- Relies on the C preprocessor, variadic macros, `_Static_assert`, `sizeof`, and integer constant expressions.
- Encodes HID descriptor item tags and usage IDs directly; it depends on HID report descriptor byte semantics but does not include other headers itself.
- The generated usage definitions depend on the naming and numeric assignments from HID Usage Tables data used by the generator.

## Integration Points
- Intended for HID BPF program sources under `drivers/hid/bpf/progs` that need to provide fixed or replacement report descriptors as byte arrays.
- Integrates with the kernel HID parser indirectly: arrays built with these macros become HID report descriptors consumed by the HID stack.
- `FixedSizeVendorReport()` addresses the HID integration rule that oversized runtime reports are discarded when larger than the largest descriptor-declared report.
- Usage page and usage aliases provide a stable local vocabulary for device-specific descriptors, reducing repeated numeric constants in BPF HID programs.

## Risks
- The file is marked generated; manual edits risk being overwritten and may diverge from the generator or upstream HID usage tables.
- The macros mostly validate immediate numeric ranges, not semantic descriptor correctness. Invalid item ordering, mismatched usages/counts, bad collection placement, or incorrect logical ranges can still compile.
- Some macro names are reused across HID domains, such as `Usage_SC_*` and `Usage_BS_*`, so readers must pair usage aliases with the active `UsagePage_*` context.
- `FixedSizeVendorReport(bytes_)` subtracts one for the report ID byte; passing zero or a nonconstant expression would produce an invalid descriptor shape or miss compile-time intent.
- The `_Static_assert` strategy assumes constant-like macro arguments. Nonconstant values or expressions with side effects are inappropriate in descriptor initializers.
- Descriptor byte tags are hard-coded, so generator mistakes or HID table updates can propagate broadly to every BPF program including this helper.

## Test/Build Signals
- The primary safety signal is compilation: `_Static_assert` failures catch out-of-range constants for signed/unsigned 4-, 8-, 16-, and 32-bit descriptor fields.
- Successful compilation of HID BPF programs that include this header confirms macro syntax, typedef visibility, and descriptor initializer compatibility.
- Runtime validation is provided downstream by the HID parser when the generated byte arrays are consumed; parser errors or missing evdev/input behavior would indicate descriptor composition issues not caught by this header.
- Because the helper is generated, regeneration diffs should be reviewed for changed usage IDs, width suffixes, and any edits to the manually maintained composition macros.
