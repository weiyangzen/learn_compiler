# Research: sources/llvm-project/flang/test/Driver/input-from-stdin/lit.local.cfg

## Purpose
Disables pipefail for stdin driver tests where `flang` may exit before the producer command completes.

## Important APIs/Data Structures
The only configured datum is `config.pipefail = False`.

## Control Flow
Lit loads this local config for tests in the `input-from-stdin` directory before executing shell pipelines.

## Dependencies
Depends on lit's local configuration mechanism and the parent Flang driver test config.

## Integration Points
Integrated with stdin tests that pipe data into `%flang`, preventing producer-side broken-pipe status from masking the compiler result being tested.

## Risks
Risk is hiding real producer failures in this directory, so it should remain narrowly scoped.

## Test/Build Signals
Test signal is stable stdin driver tests under both internal and external lit shells.
