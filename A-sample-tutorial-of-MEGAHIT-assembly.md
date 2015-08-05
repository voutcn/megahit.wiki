We use a human gut dataset ([SRR341725][SRR341725]) in this tutorial.

## 1. Install MEGAHIT

```bash
# clone MEGAHIT to the folder "megahit"
git clone https://github.com/voutcn/megahit.git
# compile MEGAHIT
cd megahit
make -j
# test MEGAHIT
make test
# go back to the original directory 
cd ..
```

## 2. Download the data

```
wget http://www.bio8.cs.hku.hk/dataset/MEGAHIT/SRR341725_1.fastq.gz
wget http://www.bio8.cs.hku.hk/dataset/MEGAHIT/SRR341725_2.fastq.gz
```


## 3. Assemble

```bash
megahit/megahit -1 SRR341725_1.fastq.gz -2 SRR341725_2.fastq.gz -o SRR341725.megahit_asm
```

When the assembly finishes, you will see a screen message like:

> --- [Wed Aug  5 15:27:33 2015] Merging to output final contigs ---

> --- [STAT] 70771 contigs, total 117990591 bp, min 200 bp, max 217183 bp, avg 1667 bp, N50 3897 bp

> --- [Wed Aug  5 15:27:35 2015] ALL DONE. Time elapsed: 1992.627266 seconds ---

Assembled contigs are located in *SRR341725.megahit_asm/final.contigs.fa*.

### Hints

* Single-end reads could be specified by `-r`
* Interleaved PE reads could be specified by `--12`
* `-r`, `--12`, `-1` and `-2` could be specified by multiple times for assembling multiple libraries; be careful that files in `-1` and `-2` should be paired and in order

## 4. Calculate contig coverage and extract unassembled reads

**Here we only demonstrate how to calculate the contigs using [BBMap][BBMap]. You may pass the contigs any other subsequent analyses.**

To be filled...

[SRR341725]: http://www.ncbi.nlm.nih.gov/sra/?term=SRR341725
[BBMap]: http://sourceforge.net/projects/bbmap/