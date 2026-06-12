# Research: sources/linux/tools/testing/selftests/alsa/alsa-local.h

## Purpose
Declares shared ALSA configuration helper APIs and per-card configuration state used by ALSA selftests.

## Important APIs/Data Structures
Exports helpers to load/free config, query config trees and typed values, load custom alsa-lib config, and get card-specific config. Defines `struct card_cfg_data` and external `conf_cards`.

## Control Flow
No runtime flow; it defines interfaces implemented by `conf.c` and consumed by PCM/mixer tests.

## Dependencies
Depends on `alsa/asoundlib.h` and local kselftest consumers.

## Integration Points
Included by `conf.c`, `mixer-test.c`, and `pcm-test.c`.

## Risks
All callers share the global `conf_cards` list; lifetime is governed by `conf_load()`/`conf_free()`.

## Test/Build Signals
Compile-time type checking against alsa-lib is the main signal; runtime behavior comes from `conf.c`.
