# Research: sources/linux/tools/power/pm-graph/bootgraph.py

## Purpose
This Python tool analyzes Linux boot timing from dmesg and optional ftrace function-graph logs, then generates an HTML boot timeline up to init process start and last initcall completion.

## Important APIs/Data Structures
`SystemValues` extends `sleepgraph.SystemValues` with bootgraph-specific defaults, kernel parameter generation, bootloader/cron helpers, and ftrace filter validation. `Data` extends `sleepgraph.Data` with kernel/user phase timelines, initcall records, ftrace association, and details printing. Major functions include `parseKernelLog`, `parseTraceLog`, `retrieveLogs`, `createBootGraph`, `updateCron`, `updateGrub`, `updateKernelParams`, `doError`, and `printHelp`.

## Control Flow
Command-line parsing configures modes such as current log capture, redo from `-dmesg`/`-ftrace`, ftrace statistics/callgraph, reboot/manual reboot, utility commands, output directory, and result export. For new tests it may require root, configure ftrace, retrieve logs, and later parse them. `parseKernelLog` scans dmesg initcall_debug lines into kernel/user phase actions. `parseTraceLog` groups function-graph lines into callgraphs and attaches them to matching initcalls. `createBootGraph` builds the HTML timeline, stats, embedded logs, optional callgraphs, and result stamps.

## Dependencies
It imports standard Python modules plus `sleepgraph as aslib`. Runtime dependencies include dmesg, ftrace tracefs/debugfs, root privileges for live capture/reboot/kernel parameter changes, grub tools for automated reboot mode, crontab, and HTML/CSS/JS helpers from sleepgraph.

## Integration Points
The pm-graph Makefile installs this script as `bootgraph`. It shares configuration and rendering infrastructure with sleepgraph. It writes dmesg/ftrace/html/result artifacts in test output directories and can edit grub/crontab for reboot-based capture.

## Risks
Automated reboot mode modifies `/etc/default/grub` and root crontab and must restore them correctly. Parsing depends on kernel log formats (`calling ...`, `initcall ... returned ... after ... usecs`) and ignores boot events after 120 seconds. Ftrace callgraph output can be very large. Several file operations move system files and use broad exception handling, so failures need careful cleanup.

## Test/Build Signals
Use `bootgraph.py -h` and `-v` for basic script checks. Redo tests with captured dmesg/ftrace files avoid system mutation. Live tests require root and should cover no initcall data, ftrace disabled, callgraph enabled, manual reboot instructions, grub detection, cronjob restoration, and generated HTML validity.
