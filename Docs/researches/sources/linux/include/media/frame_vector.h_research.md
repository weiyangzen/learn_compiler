# Research: sources/linux/include/media/frame_vector.h

## Purpose
Defines the media helper container used to pin user virtual address ranges as either page pointers or PFNs for later DMA or buffer access.

## Important APIs/Data Structures
- struct frame_vector tracks allocated frame slots, populated frame count, whether page refs were taken, storage mode, and the flexible ptrs array.
- frame_vector_create()/frame_vector_destroy() allocate and free the container.
- get_vaddr_frames() pins or collects frames from a virtual address range; put_vaddr_frames() releases them.
- frame_vector_to_pages(), frame_vector_to_pfns(), frame_vector_pages(), and frame_vector_pfns() convert/access the stored representation.

## Control Flow
Callers create a vector sized for the expected frame count, fill it with get_vaddr_frames(), access it through page or PFN helpers, and then call put_vaddr_frames() before destroying it. The inline accessors lazily convert the representation when the caller asks for pages or PFNs.

## Dependencies
- Kernel page and ERR_PTR conventions are assumed by the inline helpers.
- The implementation is outside this header, but the contract is tied to frame_vector.c and memory-management pinning rules.

## Integration Points
- Used by media buffer paths that need to bridge user virtual memory to page/PFN based hardware or DMA logic.
- The bool flags expose whether the caller must release page references and whether ptrs contains struct page pointers or numeric PFNs.

## Risks
- Incorrect conversion assumptions can mix PFN and page pointer interpretation.
- Missing put_vaddr_frames() can leak page references; calling it on an unfilled vector can corrupt lifecycle assumptions.
- frame_vector_pages() can return ERR_PTR(), so callers must check before dereferencing.

## Test/Build Signals
Build coverage should compile users of both page and PFN accessors. Runtime signals are successful pin/unpin on user buffers, correct error propagation from frame_vector_to_pages(), and no page-ref leaks under buffer teardown.
