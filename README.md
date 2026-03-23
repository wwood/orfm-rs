
*UPDATE*: OrfM-rs has been merged into the original [OrfM](https://github.com/wwood/OrfM) (replacing the C version as of v2.0.0), so this repo is going read-only.



# orfm-rs

A pure-Rust port of [OrfM](https://github.com/wwood/OrfM), a simple and not slow open reading frame (ORF) caller. Finds all open reading frames (ORFs) in FASTA/FASTQ sequences by searching all six reading frames for continuous stretches of codons without stop codons, then translates them to amino acid sequences.

## License

orfm-rs is licensed under the [GNU Lesser General Public License v3.0](https://www.gnu.org/licenses/lgpl-3.0.en.html) (LGPL-3.0).

## Citation
Since the algorithm was devised for the original version of OrfM, best to cite that:

Ben J. Woodcroft, Joel A. Boyd, and Gene W. Tyson. [_OrfM: A fast open reading frame predictor for metagenomic data_](http://bioinformatics.oxfordjournals.org/content/32/17/2702). (2016). Bioinformatics. doi:10.1093/bioinformatics/btw241.
