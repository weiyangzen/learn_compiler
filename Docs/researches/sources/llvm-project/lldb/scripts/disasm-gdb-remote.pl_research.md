# Research: sources/llvm-project/lldb/scripts/disasm-gdb-remote.pl

## Purpose
This Perl script decodes GDB remote protocol logs into more readable command/response descriptions. It understands common GDB remote packets, LLDB extensions, stop replies, memory/register payloads, timing information, and architecture-specific register layouts.

## Important APIs/data structures
Global register maps in `%reg_map` describe register names and extraction/format handlers for i386, ARM, and x86_64 in GDB and LLDB layouts. `%cmd_callbacks` maps command characters to `dump_*_cmd` functions, and `%rsp_callbacks` maps current command context to response dumpers. Key helpers include `extract_command`, `strip_checksum`, `get_hex`, `get_addr`, `get_hex_string`, typed extractors such as `get8` through `get256`, and stop-reply dumpers.

## Control flow
The script parses options with `getopts`, optionally selects a predefined register set with `-r`, then processes log lines. Packet text is split into character arrays, checksums are stripped, commands are dispatched through `%cmd_callbacks`, and responses are interpreted according to the last command through `%rsp_callbacks`. Dynamic `qRegisterInfo` responses can populate the active register layout, after which register reads/writes are decoded field by field.

## Dependencies
It depends on Perl core modules `strict` and `Getopt::Std`. It does not call LLDB APIs; it consumes textual logs produced by LLDB/debugserver/lldb-server.

## Integration points
The tool integrates with gdb-remote logging workflows. Developers can pipe or pass LLDB packet logs into it to inspect protocol traffic, register contents, memory operations, breakpoints/watchpoints, `vCont`, attach, allocation, thread suffixes, and stop replies.

## Risks
The decoder is stateful: response interpretation depends on the most recent command and selected or discovered register layout. New protocol packets may fall through to raw output. Register maps can become stale, and some architectures are absent. The parser is character-array oriented and can misdecode malformed, truncated, or escaped binary payloads.

## Test/build signals
Useful signals are readable output for known packet logs and correct decoding of register values for each supported `-r` map. Since it is a script, build validation is syntax/load success plus manual or fixture-driven log decoding.
