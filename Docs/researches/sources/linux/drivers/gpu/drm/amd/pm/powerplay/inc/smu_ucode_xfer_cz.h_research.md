# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu_ucode_xfer_cz.h

## Purpose

`smu_ucode_xfer_cz.h` describes the Carrizo-style SMU microcode transfer and save/restore job format. It is a binary metadata contract between the host driver and SMU firmware for loading ucode blobs, saving/restoring registers or firmware regions, initializing SMU-requested DRAM regions, and interpreting metadata commands.

The file is purely declarative. It provides task, job, ucode, size, and metadata command constants plus compact structures used to build a table of contents.

## Important APIs and Data Structures

There are no functions. The important exported interface is the TOC/task layout.

Core constants:

- `NUM_JOBLIST_ENTRIES` is 32.
- Task types cover no-op, ucode load/save, register load/save, and initialize operations.
- Task register arguments distinguish SMC indirect, MMIO, FCH, and UNB register spaces.
- Initialization arguments cover MM power logging and clock-table initialization.
- Job IDs identify save/restore sequences for GFX, FCH, UNB, GMC, and GNB.
- `IGNORE_JOB` and `END_OF_TASK_LIST` mark disabled jobs and task-list termination.
- Ucode IDs enumerate SDMA, CP, GMCON, RLC, and DMCU components.
- Mask and size macros provide per-ucode selection bits and expected byte sizes.

Important structures:

- `data_64_t` stores a 64-bit address as explicit high and low 32-bit words.
- `struct SMU_Task` stores a task type, argument, next-task index, target address, and byte size.
- `struct TOC` stores the fixed `JobList` and a flexible array of `SMU_Task` entries.
- `SMU_MetaData_Mode0` through `SMU_MetaData_Mode3` describe register metadata commands with address/data or address/mask/value fields.

Metadata command constants distinguish write modes, delay, register-space changes, and whether a command applies on save or load. `METADATA_CMD_ARG_MASK` and `METADATA_CMD_ARG_SHIFT` define how command arguments are encoded.

## Control Flow

This header encodes a linked task-list control flow:

1. The driver or firmware consumer selects a job ID from `JobList`.
2. The job entry points to a task index or `IGNORE_JOB`.
3. Each `SMU_Task` performs an operation such as ucode load, ucode save, register save, register restore, or initialization.
4. `next` links to the following task until `END_OF_TASK_LIST`.
5. Metadata commands attached to ucode or register operations perform masked writes, polling-style target checks, unconditional writes, delays, or register-space switches.

The TOC allows save/restore jobs to reuse common task entries and lets firmware walk the job graph without understanding host-side data structures.

## Dependencies

The file depends on fixed-width integer types being visible to the includer. It does not include a types header itself.

It is tightly coupled to Carrizo SMU firmware expectations: task type IDs, job IDs, ucode IDs, masks, sizes, metadata command encodings, and the `TOC` flexible-array layout must match firmware.

The ucode identifiers also depend on the larger driver firmware-loading path that supplies addresses and sizes for SDMA, CP, RLC, GMCON, and DMCU components.

## Integration Points

The TOC integrates with firmware loading and suspend/resume save-restore paths. The driver can place ucode images and metadata in memory, fill task addresses and sizes, then let SMU firmware execute the selected job.

Register metadata integrates with low-level register spaces through `TASK_ARG_REG_SMCIND`, `TASK_ARG_REG_MMIO`, `TASK_ARG_REG_FCH`, and `TASK_ARG_REG_UNB`.

`SMU_DRAM_REQ_MM_PWR_LOG` integrates with SMU-owned logging needs by documenting the requested host DRAM region size for MM power logging.

## Risks

The fixed ucode sizes are a compatibility risk. A firmware image size change without corresponding header updates can cause truncated loads, overreads, or rejected jobs.

The TOC uses a flexible task array and numeric task links, so malformed `next` values can create invalid walks or loops unless producer code validates them.

The file has no endian annotations or packing pragmas. Consumers must ensure the binary image layout matches firmware expectations for the target platform.

Metadata command modes are compact numeric encodings. Confusing Mode1 masked writes with Mode2 target-value semantics, or applying save-only metadata on load, can corrupt registers during power transitions.

## Test and Build Signals

Build validation only checks that constants and structures compile for users. It does not prove that task lists are well formed.

Runtime signals include successful SMU ucode load jobs, successful GFX/GMC/GNB/FCH/UNB save and restore, correct register-space metadata execution, and no firmware status errors when walking the TOC.

Focused tests should validate every enabled job, all ucode masks and sizes used by the platform, partial or ignored job entries, and metadata commands that include delay and register-space switching.
