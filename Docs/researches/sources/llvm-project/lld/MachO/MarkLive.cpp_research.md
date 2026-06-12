# Research: sources/llvm-project/lld/MachO/MarkLive.cpp

## Purpose
`MarkLive.cpp` implements Mach-O dead-strip graph traversal. It marks symbols and input sections reachable from garbage-collection roots, including entry/exported/dynamically referenced/no-dead-strip symbols, explicit undefineds, initializer sections, and required runtime symbols. Unmarked sections can then be omitted by the writer.

## Important APIs/Data Structures
The public entry point is `markLive()`. Internal types include `WhyLiveEntry`, abstract `MarkLive`, and templated `MarkLiveImpl<RecordWhyLive>`. `MarkLiveImpl` uses a worklist of either raw `InputSection` pointers or `WhyLiveEntry` chains depending on whether `-why_live` reporting is active. Key methods are `enqueue`, `addSym`, `markTransitively`, `getInputSection`, and `makeEntry`.

## Control Flow
`markLive` chooses a recording or non-recording marker based on `config->whyLive`, then seeds roots from the entry symbol, exported symbols, referenced dynamic or no-dead-strip definitions, exported external definitions for dylib/bundle/export-dynamic modes, explicit `-u` symbols, local no-dead-strip symbols, `dyld_stub_binder`, no-dead-strip sections, mod init/term function pointer sections, and synthesized init-offset inputs. `markTransitively` repeatedly drains the worklist: for each live concat section it marks relocation referents and contained symbols. It then scans `S_ATTR_LIVE_SUPPORT` sections, marking them live if they point to a live symbol or section, and repeats until no new sections are found.

## Dependencies
This file depends on `Config`, output segment state for input sections, the symbol table, symbol classes, unwind-info section links, Mach-O section flags, lld error/message handling, and time tracing. It relies on `InputSection::isLive`/`markLive`, `Defined::unwindEntry`, relocation referents, and global `inputSections`.

## Integration Points
Dead stripping affects output-section layout, relocation emission, map output, unwind generation, and Objective-C/category metadata inclusion. `addSym` also marks a symbol's unwind entry, linking liveness between code and unwind metadata. `-why_live` diagnostics provide a user-facing explanation chain for why a symbol survived dead stripping.

## Risks
Root selection is policy-heavy and must match ld64 expectations. The `S_ATTR_LIVE_SUPPORT` second pass scans all input sections and can be affected by new section kinds or relocation models. Literal sections are marked by offset but only concat sections go on the traversal worklist, assuming literals have no outgoing references. Incorrect liveness can either drop required code/data or retain too much. `why_live` recording uses arena allocations and must not slow the normal path.

## Test/Build Signals
Tests should cover dead-strip roots, exported/private extern behavior, explicit undefineds, no-dead-strip symbols/sections, mod init/term functions, unwind entry retention, `S_ATTR_LIVE_SUPPORT`, coalesced weak sections, and `-why_live` output. No build or tests were run for this research report.
