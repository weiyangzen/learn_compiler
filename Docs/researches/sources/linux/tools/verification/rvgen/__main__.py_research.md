# Research: sources/linux/tools/verification/rvgen/__main__.py

## Purpose

`__main__.py` is the CLI entry point for generating kernel RV monitors or monitor containers.

## Important APIs/Data Structures

The CLI supports global `--description` and `--auto_patch`, a `monitor` subcommand with model/class/spec/type/parent options, and a `container` subcommand with model name.

## Control Flow

It parses arguments, selects `da2k`, `ha2k`, `ltl2k`, or `Container`, catches `AutomataError`, writes generated files through `print_files()`, and prints follow-up checklist/tooltips.

## Dependencies

It depends on `rvgen.dot2k`, `rvgen.ltl2k`, `rvgen.generator.Monitor`, `rvgen.container.Container`, argparse, and sys.

## Integration Points

The Makefile installs it as the `rvgen` command; generated output is meant to integrate into kernel RV monitor directories and Kconfig/Makefile wiring.

## Risks

Invalid monitor class exits with failure. Auto-patching delegates to generator behavior and can modify kernel files in place.

## Test/Build Signals

CLI success prints opening/writing messages, creates a directory named after the monitor/container, and emits Kconfig/Makefile/monitor tooltips.
