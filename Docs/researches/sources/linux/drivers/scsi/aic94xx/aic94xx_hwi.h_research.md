# Research: sources/linux/drivers/scsi/aic94xx/aic94xx_hwi.h

## Purpose
This header defines the aic94xx hardware-interface state model and helper routines. It is the main shared contract for adapter state, hardware profile data, DMA tokens, SCB tracking, sequencer queues, ports, PHY iteration, DMA allocation helpers, TC-index management, aSCB freeing, and hardware-interface function prototypes.

## Important APIs/data structures
Core structures include `asd_ha_addrspace`, `bios_struct`, `unit_element_struct`, `flash_struct`, `asd_phy_desc`, `asd_dma_tok`, `hw_profile`, `asd_ascb`, `asd_seq_data`, `asd_port`, and `asd_ha_struct`. Important macros include `ASD_MAX_PHYS`, `ASD_PCBA_SN_SIZE`, `ASD_DL_SIZE`, `ASD_BUSADDR_LO/HI`, `dev_to_asd_ha()`, `SCB_SITE_VALID()`, `for_each_sequencer()`, `for_each_phy()`, and `PHY_ENABLED()`. Inline helpers allocate/free DMA tokens/coherent buffers, initialize aSCBs, manage TC indexes, and free aSCB lists.

## Control flow
Inline allocation helpers obtain tokens from global caches and allocate coherent DMA memory from the PCI device. TC-index helpers are lock-required routines that find, set, clear, and retrieve entries in the sequence index bitmap/array. `asd_ascb_free()` asserts the aSCB is no longer on a list, releases its TC index under lock, frees its SCB DMA-pool allocation, and returns the aSCB to its slab cache. `asd_ascb_free_list()` walks an intrusive list and frees each aSCB.

## Dependencies
The header includes Linux interrupt, PCI, and DMA mapping headers plus libsas. It depends on `aic94xx.h` for logging/cache declarations and `aic94xx_sas.h` for hardware structure definitions such as `struct scb` and `struct done_list_struct`.

## Integration points
Most aic94xx implementation files include this header for access to `struct asd_ha_struct` and sequencer/hardware profile fields. `aic94xx_init.c` allocates and tears down caches/resources described here. `aic94xx_hwi.c`, task execution, TMF, SCB, and DDB management modules share aSCB and adapter-state fields from this contract.

## Risks
Many inline helpers require specific locks, especially TC-index functions; misuse can race completions, timeouts, and frees. `asd_ascb_free()` assumes `tc_index` is valid and the list is empty, so premature freeing trips `BUG_ON()` or corrupts the bitmap. DMA helpers depend on global caches having been created before use. The adapter struct is broad and shared across modules, so field semantics are easy to couple accidentally.

## Test/build signals
Build signals include clean compilation of all modules that dereference adapter, sequence, PHY, and aSCB fields. Runtime tests should validate coherent allocation/free paths, TC-index exhaustion/release, aSCB list allocation and free, PHY iteration masks, 32-bit and 64-bit DMA address splitting, and teardown after partially initialized probe failure.
