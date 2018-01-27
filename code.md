/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */

/**
 *
 * @author kcm34386
 */
public class Building CarbonFootPrint {
    //Private Variables
    private double electricBill;
    private double gasBill;
    
    //Constructor two args
    public Building (double electricBill, double gasBill){
    
                this.electricBill = electricBill;
                this.gasBill = gasBill;
    }

@Override //Cals Carbonfootprint
public double getCarbonFootPrint(double electricBill, double gasBill) { 
    return ((gasBill / 10.68) * 119.58 * 12) + ((electricBill / 0.1188) *  1232 * 12);
    
}
//gets electric bill
public double getmonthlyElectricBill() {
    return electricBill;
}
//set electric bill
public void setmonthlyElectricBill(){
    this.electricBill = electricBill;    
}
//gets gas bill
public double getmonthlyGasBill(){
    return gasBill;
}
//sets gas bill
public void setmonthlyGasBill(){
    this.gasBill = gasBill;

}

}