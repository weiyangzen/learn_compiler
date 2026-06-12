# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/bar.c

## Purpose
`bar.c` adapts GF100 BAR management for R535 GSP-RM, especially BAR1/BAR2 page-directory ownership and flush behavior.

## Important APIs/Data Structures
`r535_bar_new_` wraps an existing hardware BAR function table with RM-aware init/fini/wait/flush hooks. `r535_bar_bar2_update_pde` sends `UPDATE_BAR_PDE` RPCs. BAR2 init extracts the PDE from the VMM page directory and tells RM; BAR1 init wraps RM-provided BAR1 PDB memory. `r535_bar_flush` uses BAR2 mapping when available, otherwise falls back to NV_PFLUSH behavior.

## Control Flow
Construction allocates a replacement function table, creates a GF100 BAR, maps physical BAR2 flush space, and halves BAR2. BAR2 init publishes the page directory entry to RM and maps a zero VRAM page for flushes. BAR2 fini clears the RM PDE. Destruction unrefs flush memory, unmaps physical BAR2 space, and frees the wrapper table.

## Dependencies
It depends on GF100 BAR helpers, core MM/memory APIs, framebuffer, GSP, instmem, VMM, R535 BAR/RPC headers, and device BAR resource addresses.

## Integration Points
It lets normal NVKM BAR/VMM paths operate while GSP-RM owns BAR page directory state.

## Risks
Wrong PDE values or page shifts break BAR2 mappings. Flush behavior is suspend/resume-sensitive. Memory wrapping and kmap failures are warning paths but can leave reduced functionality.

## Test/Build Signals
Runtime signals are successful BAR1/BAR2 init, no `UPDATE_BAR_PDE` warnings, working BAR flushes, and clean fini clearing RM BAR2 PDE.
