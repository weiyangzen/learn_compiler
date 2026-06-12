# Research: sources/llvm-project/lldb/test/API/macosx/lc-note/multiple-binary-corefile/create-multibin-corefile.cpp

## Purpose
This native fixture supports the `lc-note/multiple-binary-corefile` LLDB API test. It creates the runtime symbols, Mach-O metadata, thread/register state, process behavior, or simple callable surface that the corresponding LLDB test inspects.

## Important APIs/Data Structures
- `void add_uint64(std::vector<uint8_t> &buf, uint64_t val)`
- `void add_uint32(std::vector<uint8_t> &buf, uint32_t val)`
- `std::vector<uint8_t> lc_thread_load_command(cpu_type_t cputype)`
- `void slide_macho_binary(std::vector<uint8_t> &image, uint64_t slide)`
- `int main(int argc, char **argv)`
- `uint32_t version`
- `uint32_t type`
- `uint64_t address`
- `uint64_t slide`
- `uint32_t log2_pagesize`
- `uint32_t platform`
- `uint32_t val`
- `uint64_t val`
- `uint64_t current_payload_offset = payload.size() + payload_file_offset`
- `uint32_t num_of_load_cmds = 0`
- `uint32_t size_of_load_cmds = 0`
- `uint32_t cmd`
- `uint32_t cmdsize`
- `uint64_t main_binary_cputype = CPU_TYPE_ARM64`
- `uint64_t vmaddr = UINT64_MAX`

## Control Flow
The fixture is intentionally small and deterministic. Entry points or exported helper functions initialize local state, call into companion libraries when present, trigger breakpoints or faults via comments/known lines, and return simple values so LLDB can inspect process state. Important calls and assembly markers include:
- `add_uint64`
- `push_back`
- `add_uint32`
- `lc_thread_load_command`
- `defined`
- `add_lc_note_main_bin_spec_load_command`
- `memset`
- `strcpy`
- `size`
- `uuid_parse`
- `c_str`
- `add_lc_note_load_binary_load_command`
- `add_lc_segment`
- `scan_binary`
- `fopen`
- `fprintf`
- `exit`
- `fread`
- `memcmp`
- `fseeko`

## Dependencies
- `#include <errno.h>`
- `#include <fcntl.h>`
- `#include <inttypes.h>`
- `#include <mach-o/loader.h>`
- `#include <mach/thread_status.h>`
- `#include <stdio.h>`
- `#include <stdlib.h>`
- `#include <string.h>`
- `#include <string>`
- `#include <sys/errno.h>`
- `#include <sys/stat.h>`
- `#include <sys/types.h>`
- `#include <sys/uio.h>`
- `#include <unistd.h>`
- `#include <uuid/uuid.h>`
- `#include <vector>`

## Integration Points
The file is consumed by the `lc-note/multiple-binary-corefile` Makefile or paired Python test. Its symbols, source lines, globals, strings, Mach-O load commands, inline assembly, or deliberate runtime effects are the observable surface that LLDB steps through, breaks on, saves into a core file, or queries through SB APIs. Notable string literals include:
- `main bin spec`
- `load binary`
- `r`
- `Unable to open binary '%s' to get uuid\n`
- `Failed to read magic number from input file %s\n`
- `big endian corefiles not supported\n`
- `error reading mach header from input file\n`
- `This tool creates an x86_64/arm64 corefile but`
- `the supplied binary '%s' is cputype 0x%x\n`
- `Unable to read LC_SEGMENT_64 load command.\n`
- `__TEXT`
- `Unable to read LC_UUID load command.\n`

## Risks
Behavior can depend on compiler optimization, target architecture, Darwin headers, Mach-O layout, codesigning, and whether symbols/debug info are preserved. Inline assembly and Mach-specific APIs are especially fragile across CPU families and OS versions. Small source-line changes may also invalidate breakpoint-by-line expectations in the paired tests.

## Test and Build Signals
The main build signal is successful compilation of this `.cpp` file through the local test Makefile. Runtime success is observed indirectly by the paired LLDB Python test through breakpoints, process state, image/module lists, register reads, expression evaluation, core-file contents, or expected return/output values.
