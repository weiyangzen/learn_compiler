# Research: sources/llvm-project/libsycl/src/device_selector.cpp

## Purpose
This file implements built-in SYCL device selector scoring and the internal device selection routine.

## Important APIs/Data Structures
It defines scoring constants, `getDevicePreference`, exported selector functions `default_selector_v`, `gpu_selector_v`, `cpu_selector_v`, `accelerator_selector_v`, `aspect_selector`, and `detail::SelectDevice`.

## Control Flow
Selectors return a nonnegative score for accepted devices and `-1` for rejected devices. `SelectDevice` enumerates all devices, evaluates the supplied selector, and chooses the highest score, using backend preference as a tie-breaker. If no device is accepted, it throws a runtime exception.

## Dependencies
The file includes SYCL device and selector headers, `detail/device_impl.hpp`, and `<algorithm>`. It depends on public device APIs and private backend access.

## Integration Points
The public `device(Selector)` constructor path likely calls `detail::SelectDevice`. `sycl-ls --verbose` prints choices for the built-in selectors.

## Risks
`getDevicePreference` currently only gives Level Zero a small bonus and has a TODO for compatible program images. `SelectDevice` dereferences `ChosenDevice` in a tie-break branch when scores are equal; because the initial score is `RejectDeviceScore`, a zero score first device avoids that path, but changes to initialization/scoring could make this fragile.

## Test/Build Signals
`sycl-ls` exercises built-in selector choices in verbose mode. More direct tests should check aspect deny/require behavior and no-device exception paths.
