# Research: sources/linux/tools/testing/selftests/mm/va_high_addr_switch.c

## Purpose
`va_high_addr_switch.c` tests high virtual-address allocation behavior around architecture-specific address-space switch boundaries, including ordinary anonymous mappings and optional hugetlb mappings.

## Important APIs/Data Structures
- Defines address boundary constants for 128 TB and 256 TB switch points.
- `struct testcase` captures hint address, size, `mmap()` flags, message, and expectations for low-address allocation or keeping the mapping.
- Runtime globals hold ordinary and hugetlb testcase arrays and the chosen switch hint.
- Uses `default_huge_page_size()`, `mmap()`, `munmap()`, `memset()`, and kselftest return codes.

## Control Flow
- `main()` skips unsupported architectures, initializes testcases, runs ordinary mappings, and optionally runs hugetlb mappings when `--run-hugetlb` is passed.
- `testcases_init()` chooses the switch boundary based on architecture and page size, creates test vectors, and copies them into global arrays.
- `run_test()` maps each case, verifies that low-address-required cases did not land above the switch hint, touches successful mappings, and unmaps unless `keep_mapped` is set.
- On arm64, `high_address_present()` probes whether userspace VA width exceeds 48 bits.

## Dependencies
- Depends on `vm_util.h` for hugepage size and `kselftest.h` for pass/skip/fail codes.
- Architecture support is limited to powerpc64, x86_64, and arm64 with high VA support.
- Hugetlb cases require available hugepages and are usually invoked through the companion shell wrapper.

## Integration Points
- `va_high_addr_switch.sh` performs environment gating and hugepage setup before invoking this binary with `--run-hugetlb`.
- Can run standalone without hugetlb argument for anonymous mapping coverage.

## Risks
- Hard-coded virtual address thresholds are architecture-sensitive and must track kernel address selection rules.
- Tests that keep mappings intentionally influence later address selection cases.
- Hugetlb cases depend on system hugepage pool and default hugepage size.

## Test/Build Signals
- Prints each mapping expression, returned address, and `OK` or `FAILED`.
- Returns `KSFT_SKIP` on unsupported architecture, `KSFT_PASS` when all requested cases pass, and `KSFT_FAIL` otherwise.
