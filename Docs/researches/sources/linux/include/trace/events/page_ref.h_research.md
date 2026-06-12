# Research: sources/linux/include/trace/events/page_ref.h

## Purpose
Defines the `page_ref` trace system for page reference-count set, modify, test, freeze, and unfreeze operations.

## Important APIs/Data Structures
`page_ref_mod_template` backs `page_ref_set`, `page_ref_mod`, and `page_ref_unfreeze`; `page_ref_mod_and_test_template` backs `page_ref_mod_and_test`, `page_ref_mod_and_return`, `page_ref_mod_unless`, and `page_ref_freeze`. Events record page pointer/PFN, flags, count deltas, and result values.

## Control Flow
Page reference helpers emit tracepoints around count mutations. The fast assignment captures current reference state and page flags before printing with mm flag helpers.

## Dependencies
Includes `linux/types.h`, `linux/page_ref.h`, `linux/tracepoint.h`, and `trace/events/mmflags.h`.

## Integration Points
Memory-management debugging can enable `page_ref:*` to trace ownership and lifetime bugs for specific pages or PFNs.

## Risks
This can be extremely high volume and intrusive if enabled globally. Page pointers/PFNs expose memory layout. The trace observes refcount transitions but does not by itself prove ownership correctness.

## Test/Build Signals
Build validates page-ref helper signatures. Runtime signals are balanced refcount mutations around allocation/free or targeted page-owner debugging.
