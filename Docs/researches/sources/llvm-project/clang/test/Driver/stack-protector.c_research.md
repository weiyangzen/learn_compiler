# Research: sources/llvm-project/clang/test/Driver/stack-protector.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/stack-protector.c`
Purpose: checks default and explicit stack-protector levels, buffer-size parameter forwarding, and platform defaults for OpenBSD, PS4, and Darwin/watchOS/iOS/DriverKit. Important outputs are `-stack-protector` levels `1/2/3` and optional `-stack-protector-buffer-size`; integration role is target-default hardening policy. Risk: default-hardening changes on platform toolchains are high-impact and easy to miss without this file.
