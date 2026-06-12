# Research: sources/linux/scripts/tracing/ftrace-bisect.sh

## Purpose
`ftrace-bisect.sh` splits a list of ftrace-filterable functions into test and non-test halves to help bisect which traced function crashes or hangs a system.

## Important APIs/Data Structures
The script takes `full-file`, `test-file`, and `non-test-file`. It uses line counts from `wc -l`, midpoint variables `x` and `y`, and `sed` ranges to create halves.

## Control Flow
After usage validation, it counts lines in the full list. If only one line remains, it prints the likely bad function and exits. It verifies the full file exists, prompts before overwriting existing output files, then writes the first half to the test file and the second half to the non-test file.

## Dependencies
It depends on Bash, `cat`, `wc`, `sed`, interactive stdin for overwrite prompts, and user workflow in `/sys/kernel/tracing`.

## Integration Points
The script supports manual ftrace debugging workflows around `available_filter_functions`, `set_ftrace_filter`, `current_tracer`, and `set_ftrace_notrace`.

## Risks
It is interactive and intended for root tracing sessions. It does not quote file variables, so paths with spaces are unsafe. The debugging workflow can deliberately enable tracing that crashes the machine.

## Test/Build Signals
The immediate signal is two output files whose line counts split the input roughly in half. Completion of a bisect is indicated by the one-line case printing the suspected bad function.
