# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/WriteMemoryRequestHandler.cpp

## Purpose
This handler implements DAP `writeMemory`, decoding client-supplied base64 data and writing it into the stopped target process.

## Important APIs/Data Structures
- `WriteMemoryRequestHandler::Run` consumes `WriteMemoryArguments` and returns `WriteMemoryResponseBody`.
- `args.memoryReference + args.offset` computes the write address.
- `llvm::decodeBase64` converts DAP data to raw bytes.
- `lldb::SBProcess::GetMemoryRegionInfo` verifies writability when partial writes are disallowed.
- `SBProcess::WriteMemory` performs the actual memory write.
- `SendInvalidatedEvent` tells clients that cached views may be stale.

## Control Flow
The handler requires a stopped process and non-empty data. It decodes base64 payload into a byte buffer. If `allowPartial` is false, it walks memory regions covering the full requested range and fails if any region lookup fails or lacks write permission. It writes the bytes through the process, fails if zero bytes were written, returns the byte count, and sends an `all` invalidated event.

## Dependencies
The file depends on `DAP.h`, `EventHelper.h`, `JSONUtils.h`, protocol event/request definitions, LLDB memory-region/process APIs, and LLVM base64/string helpers.

## Integration Points
This request complements `readMemory` and variable mutation. The invalidated event prompts clients to refresh variables, memory, and other debug views after direct memory modification.

## Risks
Address arithmetic can overflow if memory references and offsets are extreme. The region-walk uses inclusive end addresses and assumes `GetRegionEnd() + 1` advances safely. When `allowPartial` is true, the write is attempted directly and errors depend on LLDB's partial write behavior.

## Test/Build Signals
Tests should cover stopped-state enforcement, empty data, invalid base64, non-writable regions, multi-region writes, partial writes, and invalidation event emission. Build coverage requires LLVM base64 support and LLDB process memory APIs.
