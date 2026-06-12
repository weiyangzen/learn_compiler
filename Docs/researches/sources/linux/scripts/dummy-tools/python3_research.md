# Research: sources/linux/scripts/dummy-tools/python3

## Purpose
This script is a dummy Python 3 command for probe contexts. It exits successfully without executing any Python code.

## Important APIs/data structures
- The only command is `true`.

## Control flow
Every invocation runs `true` and exits with status zero.

## Dependencies
It depends on `/bin/sh` and the shell `true` utility/builtin.

## Integration points
It can satisfy checks that only require a successful `python3` invocation in dummy-toolchain configuration paths.

## Risks
It produces no output and cannot run scripts. Any build stage expecting Python-generated files would fail or produce missing artifacts if this dummy is used.

## Test/build signals
The expected signal is a zero exit status from simple Python availability probes, not successful Python script execution.
