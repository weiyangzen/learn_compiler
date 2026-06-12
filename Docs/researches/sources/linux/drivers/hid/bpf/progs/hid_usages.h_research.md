# Research: sources/linux/drivers/hid/bpf/progs/hid_usages.h

## Purpose
This generated header is a symbolic catalog of HID usage pages and usage IDs for HID-BPF programs. It lets BPF-side HID report descriptor code refer to HID specification names such as `HidUsagePage_GenericDesktop`, `HidUsage_GD_Mouse`, `HidUsage_KK_KeyboardA`, or `HidUsage_Con_PlayPause` instead of hard-coded numeric literals. The file is data-only and explicitly marked generated, so it is an input to descriptor-writing code rather than a manually maintained implementation file.

## Important APIs/Data Structures
- `#pragma once` is the only include guard mechanism.
- `HidUsagePage_*` macros define HID usage page numbers, including common pages such as Generic Desktop, Keyboard/Keypad, LED, Button, Consumer, Digitizers, Sensors, and FIDO Alliance.
- `HidUsage_*` macros define usage IDs within pages. Prefixes group values by page, for example `GD` for Generic Desktop, `KK` for Keyboard/Keypad, `LED`, `TD` for Telephony Device, `Con` for Consumer, and later specialized groups such as scanner, scale, magnetic stripe reader, camera control, arcade, and FIDO.
- Values are plain integer constants, mostly 8-bit or 16-bit HID usage IDs. They are not pre-shifted with the page number and do not encode full Linux `HID_UP_* | usage` values.
- There are no structs, functions, enums, or runtime objects.

## Control Flow
There is no runtime control flow. Including code consumes this header through C preprocessor expansion. A HID-BPF report descriptor helper can select a usage page macro and then one or more usage macros, after which separate descriptor-building macros encode the numeric values into HID descriptor bytes. Any behavioral effect happens later when the generated descriptor bytes are parsed by the HID core.

## Dependencies
- Depends on the C preprocessor only; it does not include kernel headers or require types.
- Semantically depends on the HID Usage Tables used by the generator that produced the file.
- Intended companion to HID-BPF descriptor helper headers in the same `drivers/hid/bpf/progs` area, especially code that emits `UsagePage` and `Usage` descriptor items.
- The header's correctness depends on generated naming remaining stable for BPF sources that include these symbols.

## Integration Points
- HID-BPF programs can include this header to build replacement or fixed HID report descriptors with readable symbolic names.
- The generated constants integrate indirectly with the kernel HID parser: descriptor helper macros turn them into bytes, and the parser maps the resulting usages into HID fields and input events.
- Because usage IDs are page-local, callers must pair `HidUsage_*` constants with the correct `HidUsagePage_*` value.
- The file is a generated artifact, so the true integration point for changes is the generator and HID usage-table source, not manual edits to this header.

## Risks
- The macros are untyped integers. The compiler cannot prevent combining a usage with the wrong usage page.
- Duplicate short prefixes can be easy to misread, for example Simulation Controls and Sport Controls both appear as `SC` in different parts of the generated names.
- If the generator emits an incorrect numeric value, descriptor code still compiles but devices may map to the wrong controls.
- Since the file is generated, direct edits risk being overwritten and can hide problems that should be fixed in the generator.
- The file does not provide range checks; validation must come from descriptor helper macros or downstream HID parsing.

## Test/Build Signals
- Build signal: HID-BPF programs that include this header should compile without missing macro definitions for expected HID usage names.
- Build signal: generated output should remain deterministic enough that diffs show only intentional usage-table changes.
- Runtime signal: HID descriptors using these constants should parse successfully and produce expected HID/input mappings.
- Regression signal: descriptor fixes should be tested on affected devices or with HID parser-level tests because this header cannot validate page/usage semantics by itself.
