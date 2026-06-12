# Research: sources/linux/tools/sched/root_domains_dump.py

## Purpose
This drgn script prints the unique scheduler root domains currently referenced by CPU runqueues. It avoids duplicate output by tracking root-domain addresses already seen.

## Important APIs/Data Structures
`print_root_domains_info()` reads `prog['runqueues']` and `prog['def_root_domain']`. It uses a Python `set` of integer addresses to identify unique `rq.rd` pointers. It prints cpumasks with `cpumask_to_cpulist(root_domain.span[0])`.

## Control Flow
After argument parser setup, the script iterates possible CPUs, resolves each runqueue, extracts `rq.rd`, skips already seen root-domain addresses, labels the default domain specially, and prints the CPU that led to discovery plus span/online masks. Exceptions are reported per CPU.

## Dependencies
It requires drgn, kernel scheduler debug/BTF information, and access to runqueue/root-domain memory. It imports common and Linux drgn helpers.

## Integration Points
The script integrates with scheduler domain debugging and can be run as a drgn script against a live kernel or vmcore. It is useful when CPU partitioning, hotplug, or deadline/root-domain state is under investigation.

## Risks
The `Online` line prints `root_domain.span[0]` instead of an online mask field, so it likely duplicates the span rather than reporting actual online CPUs. Structure changes can break `rq.rd`, `span`, or default-domain address comparisons.

## Test/Build Signals
There is no build step. Success starts with `Retrieving (unique) Root Domain Information:` and prints one block per unique root-domain pointer. Faults and missing fields are reported without stopping the full CPU scan.
