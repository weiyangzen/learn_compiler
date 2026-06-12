# Research: sources/linux/tools/kvm/kvm_stat/kvm_stat.txt

## Purpose
This AsciiDoc file is the source manual page for `kvm_stat`, documenting its purpose, requirements, command-line options, interactive commands, and examples.

## Important APIs/Data Structures
The document describes the `kvm_stat` command interface rather than code structures. It covers modes such as batch, CSV logging, debugfs, tracepoints, field filtering, guest/pid filtering, delay selection, and zero-record skipping.

## Control Flow
Documentation flow starts with synopsis and description, lists runtime requirements, explains options, lists interactive commands, then provides examples and author/copyright sections.

## Dependencies
It depends on AsciiDoc/a2x processing through the local Makefile to generate `kvm_stat.1`.

## Integration Points
It is consumed by `tools/kvm/kvm_stat/Makefile` for manpage generation and should stay aligned with options implemented in the `kvm_stat` Python script.

## Risks
The main risk is documentation drift: options, defaults, required permissions, or interactive commands can change in the script without matching updates here.

## Test/Build Signals
`make man` in the `kvm_stat` directory validates AsciiDoc processing. Manual review should compare documented options and interactive keys with `get_options()` and `Tui._show_help_interactive()`.
