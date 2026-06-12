# Research: sources/linux/arch/arm/mach-sa1100/include/mach/bitfield.h

## Purpose
This header provides the generic bitfield encoding helpers used throughout the old SA1100 register headers. It standardizes how register fields are described and how callers derive masks, shifts, insertions, and extractions from those descriptions.

## Important APIs/Data Structures
The core API is `Fld(size, shift)` plus derived helpers `FSize`, `FShft`, `FMsk`, `FAlnMsk`, `F1stBit`, `FInsrt`, and `FExtr`. The `UData()` macro smooths over C versus assembly contexts so the same field descriptions can be used in both languages.

## Control Flow
There is no runtime control flow; every operation is constant-foldable macro expansion. In practice, higher-level register headers create encoded fields and runtime code uses these helpers to construct exact MMIO values.

## Dependencies
The file is intentionally stand-alone except for `__ASSEMBLY__`. It is pulled in by `SA-1100.h`, which makes it foundational for most other mach-sa1100 register definitions.

## Integration Points
Within this subset it directly supports suspend assembly in `sleep.S`, memory-controller fields in `SA-1100.h`, and any C code building register values from encoded fields. It is the glue that makes the large register header readable and reusable.

## Risks
Macro misuse is easy: callers can forget to mask values before insertion or can pass invalid field sizes that still compile. Since everything is untyped preprocessor logic, errors surface as malformed register writes rather than clean compiler diagnostics.

## Test/Build Signals
The clearest build signal is successful preprocessing and assembly of both C and `.S` consumers. Runtime signals are indirect: all register programming based on `Fld()` conventions, especially suspend and controller timing paths, must behave correctly.
