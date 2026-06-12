# Research: sources/linux/tools/power/pm-graph/config/example.cfg

## Purpose
This is a comprehensive example sleepgraph configuration for a generic S3 suspend-to-memory test. It documents common settings, advanced options, debug controls, and custom timeline section structure.

## Important APIs/Data Structures
The main `[Settings]` keys include `mode: mem`, output directory template, `rtcwake`, `addlogs`, `sync`, `result`, `gzip`, process/dev/callgraph controls, multi/x2 controls, delay controls, minimum device/callgraph lengths, precision, and override flags. It also includes commented examples for runtime suspend, display control, custom commands, device filters, ftrace buffer size, and kprobe timeline sections.

## Control Flow
There is no direct execution. Sleepgraph reads uncommented settings, so this profile runs a suspend-to-mem test with logs, sync, result file, gzip, internal timeline functions overridden, and callgraph disabled unless edited.

## Dependencies
It depends on sleepgraph's config parser, rtcwake, suspend support, ftrace when dev/callgraph features are enabled, and output directory template expansion.

## Integration Points
The Makefile does not install this example in the shown install target, but it serves as source documentation for users creating custom pm-graph profiles.

## Risks
Because override flags are set true without accompanying active function sections in the shown portion, users can unintentionally suppress default timeline entries if they copy this file without adding custom functions. Options like gzip/result/sync alter output and system behavior.

## Test/Build Signals
Run `sleepgraph.py -config config/example.cfg` on a test system and verify logs, result file, gzip handling, suspend/resume capture, and generated HTML. Config parser tests should verify commented lines are ignored.
