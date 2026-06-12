# Research: sources/linux/drivers/scsi/mpt3sas/mpt3sas_trigger_pages.h

## Purpose
Defines MPI extended configuration pages used to persist MPT3SAS driver diagnostic trigger settings in firmware/controller configuration space.

## Important APIs/Data Structures
The header defines ext-page type `MPI2_CONFIG_EXTPAGETYPE_DRIVER_PERSISTENT_TRIGGER`, page versions for driver trigger pages 0 through 4, validity flags in page 0, and fixed limits for master, MPI event, SCSI sense, and IOCStatus/loginfo triggers. Page typedefs include `Mpi26DriverTriggerPage0_t`, `Mpi26DriverTriggerPage1_t`, `Mpi26DriverTriggerPage2_t`, `Mpi26DriverTriggerPage3_t`, and `Mpi26DriverTriggerPage4_t`.

## Control Flow
There is no executable flow. The page layouts map persistent trigger state to page 0 flags and page-specific trigger arrays: page 1 master bitmask, page 2 MPI event entries, page 3 SCSI sense entries, and page 4 IOCStatus/loginfo entries.

## Dependencies
Includes `mpi/mpi2_cnfg.h` for `MPI2_CONFIG_EXTENDED_PAGE_HEADER` and MPI integer aliases. Consumers depend on the controller firmware accepting the Broadcom driver persistent trigger ext-page type.

## Integration Points
The definitions are consumed by mpt3sas config/control code that reads or writes persistent trigger pages and translates them to the runtime trigger structures in `mpt3sas_trigger_diag.h`.

## Risks
These structures must match firmware layout exactly, including reserved fields and array counts. Page validity flags need to stay synchronized with which pages have meaningful entries. Mis-sized arrays or wrong endianness handling in users can corrupt persistent trigger settings.

## Test/Build Signals
Build should verify the included MPI config header supplies all base types. Runtime validation should read/write each trigger page, confirm firmware accepts page versions and ext-page type, and verify persistent values reload into runtime trigger state after reset or driver reload.
