# Research: sources/linux/tools/power/cpupower/cpupower.sh

## Purpose

`cpupower.sh` is a service helper that applies cpupower settings from environment variables, intended for system service integration.

## Important APIs and Data Structures

It reads `FREQ`, `GOVERNOR`, `MIN_FREQ`, `MAX_FREQ`, `PERF_BIAS`, and `EPP`, and accumulates failures in `ESTATUS`.

## Control Flow

If `FREQ` is set it calls `cpupower frequency-set -f`; otherwise any governor/min/max values trigger `frequency-set` with the corresponding options. It then applies performance bias with `cpupower set -b` and energy performance preference with `cpupower set -e`, returning nonzero if any command fails.

## Dependencies

It depends on `/bin/sh`, the installed `cpupower` command, and service configuration that exports the expected variables.

## Integration Points

The Makefile installs it under `libexecdir` and the generated systemd unit can call it after reading `cpupower-service.conf`.

## Risks

It suppresses command output, so failure diagnosis requires service logs or manual reruns. `FREQ` takes precedence over min/max/governor combinations.

## Test and Build Signals

Signals include service startup applying configured frequencies/policies, exit status reflecting failed cpupower invocations, and no action when all variables are empty.
