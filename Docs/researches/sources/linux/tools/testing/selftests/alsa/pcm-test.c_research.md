# Research: sources/linux/tools/testing/selftests/alsa/pcm-test.c

## Purpose
Exercises ALSA PCM devices by discovering playback/capture subdevices and running timing-based PCM I/O tests from default and per-system configuration.

## Important APIs/Data Structures
Defines card and PCM linked-list structures, timestamp helpers, discovery (`find_pcms()`, `missing_devices()`), `test_pcm_time()`, `run_time_tests()`, per-card thread worker `card_thread()`, and `main()`.

## Control Flow
`main()` loads `pcm-test.conf`, loads hardware configs, discovers PCM devices, computes a kselftest plan including missing expected devices, launches one thread per card, and each thread runs configured time tests. `test_pcm_time()` configures HW/SW params, streams two seconds of silence, and checks elapsed time within a margin.

## Dependencies
Depends on alsa-lib PCM/control APIs, pthreads, kselftest, `conf.c` helpers, sysfs-derived configuration, and available PCM devices.

## Integration Points
Built as `pcm-test`; integrates with `conf.d` and `pcm-test.conf` shipped as ALSA selftest files.

## Risks
The tests interact with real audio devices and can conflict with desktop audio. Timing checks are sensitive to scheduling and hardware behavior. Results are serialized with a mutex because kselftest output is not thread-safe.

## Test/Build Signals
Pass/fail is reported through kselftest. Missing configured cards/PCMs are explicit failures; unsupported default params become skips unless a system-specific config says they must work.
